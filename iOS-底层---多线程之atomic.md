

**关于atomic**

atomic使用的是spinlock_t锁，从名字可以看出是自旋锁。源码追踪到spinlock_t是mutex_tt类，内部使用os_unfair_lock非公平锁，并在加锁时对其进行设置`OS_UNFAIR_LOCK_DATA_SYNCHRONIZATION | OS_UNFAIR_LOCK_ADAPTIVE_SPIN`可选项 可以是互斥锁也可以是自旋锁实际使用由系统自行处理

- 给属性加上atomic修饰，可以保证属性的setter和getter都是原子性操作，即可以保证setter和getter内部是线程同步(加锁、解锁 -- PropertyLock)的。
- 它并不能保证使用属性的过程是线程安全的。比如多条线程同时访问这个属性就不能保证线程安全
- ios 开发中不推荐使用，因为频繁的加锁解锁太消耗性能；mac开发中使用较多。
- 注意: 是`内部`线程同步，不能够保证外部的线程同步，就是说无法保证外部访问的线程同步；

`atomic`性能比较差，不推荐使用，有以下几个原因：

- `atomic`使用全局的哈希表存储锁，而不是直接取到锁指针，性能会有一定影响。
- `atomic`修饰的属性对所有读写场景都会加锁，但一般是该属性只有少部分场景需要加锁。
- `atomic`读写用同一把锁，可以防止读和写，写和写，读和读 同时进行，避免线程安全问题。但读与读操作却并不需要加锁，因此不是一个高效的读写锁（多读单写）。
- `atomic`有时并不能实现写与写方法的线程同步。
如下面代码，atomic可以防止多个set方法同时调用存在的线程安全问题。比如A和B线程未设置atomic执行set，一方面set方法内部有release和retain/copy，多线程set调用可能造成对象已经释放被再次调用release导致crash；一方面受到CPU与内存最小交互字节数影响，一般64位CPU为64位。

```
// A线程执行
self.i = 1;
// B线程执行
self.i = 2;
```

但`atomic`却无法保证set方法设置的新value需要依赖旧value场景的线程安全。如下，A线程可能在执行int value = self.i + 1;时，切换到B线程，B线程执行完再来执行A线程self.i = value;，最终导致B线程的+1变得无效。
简单来说，atomic只在语句2 加锁，但要保证线程安全，需要对语句1 和语句2 同时加锁。

```
// A线程执行
self.i ++;
// B线程执行
self.i ++;

内部汇编等同于
// A线程执行
int value = self.i + 1;  // 语句1
self.i = value;    // 语句2
// B线程执行
int value = self.i + 1;
self.i = value;
```

- `atomic`也无法保证数据容器类型的线程安全，比如NSMutableArray的addObject方法
- `atomic`修饰基本数据类型比如int或float是直接使用的修改指针的方式,不会调用reallySetProperty函数(处理OC对象使用); 所以基本数据类型使用atomic或nonatomic没区别

> 为什么使用nonatomic

- 使用起来对性能的消耗很低
- 在开发中很少会出现多条线程同时访问同一个属性的情况，即使会遇到也可以通过对访问过程加锁的方式解决，没必要对属性内部加锁。

> objc-accessors.m源码

```

//加锁方案 os_unfair_lock
using spinlock_t = mutex_tt<LOCKDEBUG>;

template <bool Debug>
class mutex_tt : nocopy_t {
    os_unfair_lock mLock;
 public:
    void lock() {
        lockdebug_mutex_lock(this);
        //老版本objc4-781.2 
        os_unfair_lock_lock_with_options_inline
            (&mLock, OS_UNFAIR_LOCK_DATA_SYNCHRONIZATION);
        //新版本objc4-818.2 这里支持互斥锁和自旋锁，也就是说这是可选项
        uint32_t opts = OS_UNFAIR_LOCK_DATA_SYNCHRONIZATION | OS_UNFAIR_LOCK_ADAPTIVE_SPIN;
        os_unfair_lock_lock_with_options_inline
            (&mLock, (os_unfair_lock_options_t)opts);
    }

    void unlock() {
        lockdebug_mutex_unlock(this);

        os_unfair_lock_unlock_inline(&mLock);
    }
};

散列表
StripedMap<spinlock_t> PropertyLocks;

static inline void reallySetProperty(id self, SEL _cmd, id newValue, ptrdiff_t offset, bool atomic, bool copy, bool mutableCopy)
{
    if (offset == 0) {
        object_setClass(self, newValue);
        return;
    }

    id oldValue;
    //slot: 属性内存地址
    id *slot = (id*) ((char*)self + offset);

    if (copy) {
        newValue = [newValue copyWithZone:nil];
    } else if (mutableCopy) {
        newValue = [newValue mutableCopyWithZone:nil];
    } else {
        if (*slot == newValue) return;
        newValue = objc_retain(newValue);
    }

    if (!atomic) {//是nonatomic属性
        oldValue = *slot;
        *slot = newValue;
    } else {//是atomic属性,就对赋值过程进行加锁
        spinlock_t& slotlock = PropertyLocks[slot];
        slotlock.lock(); //加锁
        oldValue = *slot;
        *slot = newValue;        
        slotlock.unlock();//解锁
    }

    objc_release(oldValue);
}

//设置属性值
void objc_setProperty(id self, SEL _cmd, ptrdiff_t offset, id newValue, BOOL atomic, signed char shouldCopy) 
{
    bool copy = (shouldCopy && shouldCopy != MUTABLE_COPY);
    bool mutableCopy = (shouldCopy == MUTABLE_COPY);
    reallySetProperty(self, _cmd, newValue, offset, atomic, copy, mutableCopy);
}


//获取属性值
id objc_getProperty(id self, SEL _cmd, ptrdiff_t offset, BOOL atomic) {
    if (offset == 0) {
        return object_getClass(self);
    }

    // Retain release world
    id *slot = (id*) ((char*)self + offset);
    if (!atomic) return *slot; //是nonatomic属性，直接返回属性地址
        
    // Atomic retain release world  是atomic属性,就对取值过程进行加锁
    spinlock_t& slotlock = PropertyLocks[slot];
    slotlock.lock(); //加锁
    id value = objc_retain(*slot);
    slotlock.unlock();//解锁
    
    // for performance, we (safely) issue the autorelease OUTSIDE of the spinlock.
    return objc_autoreleaseReturnValue(value);
}
```

### 新版本objc4-818.2中对os_unfair_lock的可选项做了调整，这里支持互斥锁和自旋锁 

<img width="889" alt="image" src="https://user-images.githubusercontent.com/18325280/188656862-b61f4974-b4de-4ac9-9fc8-786bf395a8b9.png">


关于`OS_UNFAIR_LOCK_DATA_SYNCHRONIZATION 和 OS_UNFAIR_LOCK_ADAPTIVE_SPIN`的定义在官方源码 [lock_private文件中](https://opensource.apple.com/source/libplatform/libplatform-254.80.2/private/os/lock_private.h.auto.html)

源码英文解释：

This flag informs the runtime that the specified lock is used for data  synchronization and that the lock owner is always able to make progress  toward releasing the lock without the help of another thread in the same process. This hint will cause the workqueue subsystem to not create new  threads to offset for threads waiting for the lock. 
   
  When this flag is used, the code running under the critical section should  be well known and under your control  (Generally it should not call into  framework code). 

 This flag allows for the kernel to use adaptive spinning when the holder  of the lock is currently on core. This should only be used for locks  where the protected critical section is always extremely short.

中文对照：

OS_UNFAIR_LOCK_DATA_SYNCHRONIZATION:

该标志通知运行时，指定的锁用于数据同步，锁所有者总是能够在不需要同一进程中其他线程的帮助下释放锁。这个提示将导致工作队列子系统不创建新线程来偏移等待锁的线程。当使用该标志时，运行在临界区下的代码应该是众所周知的，并且在你的控制下(通常它不应该调用框架代码)。

OS_UNFAIR_LOCK_ADAPTIVE_SPIN:

该标志允许内核在锁的持有者处于核心位置时使用自适应旋转。这应该只用于受保护的临界区总是非常短的锁。

**面试题:**

以下代码运行结果是什么 ？

```
@property (nonatomic, copy) NSString *name;

dispatch_queue_t queue = dispatch_queue_create("jjjj", DISPATCH_QUEUE_CONCURRENT);
//    dispatch_get_global_queue(0, 0)
    for (NSInteger i = 0; i < 103330; i++) {
          dispatch_async(dispatch_get_global_queue(0, 0), ^{
            NSLog(@"%@",[NSThread currentThread]);
            // 会崩溃，objc_release方法调用野指针 EXC_BAD_ACCESS
            self.name = [NSString stringWithFormat:@"name:%ld", i];
     
        });

     }

```

字符串(非小对象存储时)会崩溃, 报objc_release方法调用野指针`EXC_BAD_ACCESS`, 
如果代码改为 `self.name = [NSString stringWithFormat:@"%ld", i];`循环103330次就不会有问题

- nonatomic 没有加同步锁，所以会在一个线程release了，又在另一个线程release，就造成多次release(过度释放)
- atomic 可以避免这种现象

第二段代码

```
    @property (atomic, strong) NSMutableArray *list;

    dispatch_queue_t queue = dispatch_queue_create("kkklll", DISPATCH_QUEUE_CONCURRENT);
    self.list = [NSMutableArray array];
    for (NSInteger i = 0; i < 103330; i++) {
        dispatch_async(queue, ^{
            //原因: addObject这个操作不是线程安全的 Thread 9: signal SIGABRT
            [self.list addObject:[NSString stringWithFormat:@"name%ld",(long)i]];
        });
     }

```

第三段代码

```
    
    @property (atomic, assign) int count;
    dispatch_queue_t queue = dispatch_queue_create("kkklll", DISPATCH_QUEUE_CONCURRENT);
    for (NSInteger i = 0; i < 103330; i++) {
        dispatch_async(queue, ^{
            
            //self.count++ 等价于 int tmp = self.count + 1; self.count = tmp;
            //atomic能保证self.count = tmp 这个赋值操作线程安全, 但不能保证int tmp = self.count + 1 线程安全,可能执行多次int tmp = self.count + 1;才执行一次self.count = tmp;
            
            self.count++;
        });
     }


```



