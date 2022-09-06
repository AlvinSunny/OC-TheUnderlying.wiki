
> 关联对象的基本认识与使用

关联对象：通过关联策略的方式对一个对象进行键值绑定，实现自由赋值、取值的目的。

关联对象是 runtime 中的API ，其中主体方法有：

```
①objc_setAssociatedObject (id _Nonnull object, const void * _Nonnull key,
                         id _Nullable value, objc_AssociationPolicy policy)     //设置关联对象

②objc_getAssociatedObject (id _Nonnull object, const void * _Nonnull key)    //获取关联对象值

③objc_removeAssociatedObjects  (id _Nonnull object)             // 删除关联对象。
```
![QQ20200302-173129@2x.png](https://upload-images.jianshu.io/upload_images/4068785-afd5526157e33778.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![QQ20200302-153058@2x.png](https://upload-images.jianshu.io/upload_images/4068785-5b19a18fec806dc2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**关联对象的底层实现原理**
>实现关联对象技术的核心对象

![QQ20200303-231638@2x.png](https://upload-images.jianshu.io/upload_images/4068785-a7cec35283d04cc9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

***源码解读***

>AssociationsManager  关联对象管理器单例 ：管理一个哈希表
```
// class AssociationsManager manages a lock / hash table singleton pair.
// Allocating an instance acquires the lock

class AssociationsManager {
    using Storage = ExplicitInitDenseMap<DisguisedPtr<objc_object>,ObjectAssociationMap>;
    static Storage _mapStorage;
//c++语法中 public: 下的成员,是类的公有成员,其他类或者主函数中可以申明个对象直接访问它
public: 
    AssociationsManager()   { AssociationsManagerLock.lock(); }
    ~AssociationsManager()  { AssociationsManagerLock.unlock(); }

    AssociationsHashMap &get() {
        return _mapStorage.get();
    }

    static void init() {
        _mapStorage.init();
    }
};
```

>AssociationsHashMap

```
// DisguisedPtr：相当于字典中的 key，这个 key的值是指向被关联对象的isa的指针的地址值 
// ObjectAssociationMap ：相当于字典中的value 

typedef DenseMap<DisguisedPtr<objc_object>, ObjectAssociationMap> AssociationsHashMap;

```

>ObjectAssociationMap

```
//  const void *  ：相当于字典中的 key
//  ObjcAssociation :相当于字典中的value 
typedef DenseMap<const void *, ObjcAssociation> ObjectAssociationMap;
```

>ObjcAssociation

```
class ObjcAssociation {
    uintptr_t _policy; //策略
    id _value; // 值
public:
    ObjcAssociation(uintptr_t policy, id value) : _policy(policy), _value(value) {}
    ObjcAssociation() : _policy(0), _value(nil) {}
    ObjcAssociation(const ObjcAssociation &other) = default;
    ObjcAssociation &operator=(const ObjcAssociation &other) = default;
    ObjcAssociation(ObjcAssociation &&other) : ObjcAssociation() {
        swap(other);
    }

    inline void swap(ObjcAssociation &other) {
        std::swap(_policy, other._policy);
        std::swap(_value, other._value);
    }

    inline uintptr_t policy() const { return _policy; }
    inline id value() const { return _value; }

    inline void acquireValue() {
        if (_value) {
            switch (_policy & 0xFF) {
            case OBJC_ASSOCIATION_SETTER_RETAIN:
                _value = objc_retain(_value);
                break;
            case OBJC_ASSOCIATION_SETTER_COPY:
                _value = ((id(*)(id, SEL))objc_msgSend)(_value, @selector(copy));
                break;
            }
        }
    }

    inline void releaseHeldValue() {
        if (_value && (_policy & OBJC_ASSOCIATION_SETTER_RETAIN)) {
            objc_release(_value);
        }
    }

    inline void retainReturnedValue() {
        if (_value && (_policy & OBJC_ASSOCIATION_GETTER_RETAIN)) {
            objc_retain(_value);
        }
    }

    inline id autoreleaseReturnedValue() {
        if (slowpath(_value && (_policy & OBJC_ASSOCIATION_GETTER_AUTORELEASE))) {
            return objc_autorelease(_value);
        }
        return _value;
    }
};
```

***实现关联对象技术的核心API***
```
//objc-runtime.mm
/**********************************************************************
* Associative Reference Support
**********************************************************************/
获取关联对象
id objc_getAssociatedObject(id object, const void *key)
{
    return _object_get_associative_reference(object, key);
}
私有方法 -- 设置关联对象
static void _base_objc_setAssociatedObject(id object, const void *key, id value, objc_AssociationPolicy policy)
{
  _object_set_associative_reference(object, key, value, policy);
}

/**
 定义 SetAssocHook
 ChainedHookFunction 用于线程安全的链式钩子函数的存储
 objc_hook_setAssociatedObject 帮助objc_setAssociatedObject()的钩子的函数类型
 */
static ChainedHookFunction<objc_hook_setAssociatedObject> SetAssocHook{_base_objc_setAssociatedObject};

设置新值 更换旧值
void objc_setHook_setAssociatedObject(objc_hook_setAssociatedObject _Nonnull newValue,
                                 objc_hook_setAssociatedObject _Nullable * _Nonnull outOldValue) {
    SetAssocHook.set(newValue, outOldValue);
}
设置关联对象
void objc_setAssociatedObject
(
id object,        被关联的对象
const void *key,  关联key
id value,         对应的值
objc_AssociationPolicy policy 关联策略
)
{
    SetAssocHook.get()(object, key, value, policy);
}
删除关联对象
void objc_removeAssociatedObjects(id object) 
{
    if (object && object->hasAssociatedObjects()) {
        _object_remove_assocations(object);
    }
}
```

> 1. objc_setAssociatedObject 方法的实现又做了一层封装，核心实现为 _object_set_associative_reference

```
void _object_set_associative_reference(id object, const void *key, id value, uintptr_t policy)
{
    // This code used to work when nil was passed for object and key. Some code
    // probably relies on that to not crash. Check and handle it explicitly.
    // rdar://problem/44094390
    if (!object && !value) return;

    if (object->getIsa()->forbidsAssociatedObjects())
        _objc_fatal("objc_setAssociatedObject called on instance (%p) of class %s which does not allow associated objects", object, object_getClassName(object));

    DisguisedPtr<objc_object> disguised{(objc_object *)object};
    ObjcAssociation association{policy, value};

    // retain the new value (if any) outside the lock.
    association.acquireValue();

    {
        AssociationsManager manager;
        AssociationsHashMap &associations(manager.get());

        if (value) {
            auto refs_result = associations.try_emplace(disguised, ObjectAssociationMap{});
            if (refs_result.second) {
                /* it's the first association we make */
                object->setHasAssociatedObjects();
            }

            /* establish or replace the association */
            auto &refs = refs_result.first->second;
            auto result = refs.try_emplace(key, std::move(association));
            if (!result.second) {
                association.swap(result.first->second);
            }
        } else {
            auto refs_it = associations.find(disguised);
            if (refs_it != associations.end()) {
                auto &refs = refs_it->second;
                auto it = refs.find(key);
                if (it != refs.end()) {
                    association.swap(it->second);
                    refs.erase(it);
                    if (refs.size() == 0) {
                        associations.erase(refs_it);

                    }
                }
            }
        }
    }

    // release the old value (outside of the lock).
    association.releaseHeldValue();
}
```

_object_set_associative_reference 方法的实现非常长，这里就分段来探索吧。

```
// This code used to work when nil was passed for object and key. Some code
// probably relies on that to not crash. Check and handle it explicitly.
// rdar://problem/44094390
 if (!object && !value) return;
```

>根据注释我们可以知道，当传入的object和key同时为nil的时候，直接返回。这样的处理是为了避免传入空值时而导致崩溃。

```
// objc-references.mm
    if (object->getIsa()->forbidsAssociatedObjects())
        _objc_fatal("objc_setAssociatedObject called on instance (%p) of class %s which does not allow associated objects", object, object_getClassName(object));

// objc-runtime-new.h        
bool forbidsAssociatedObjects() {
    return (data()->flags & RW_FORBIDS_ASSOCIATED_OBJECTS);
}
```

>判断要进行关联的对象是否禁用掉了关键引用，这里是通过对象的isa的class_rw_t的flags 属性与上一个宏 RW_FORBIDS_ASSOCIATED_OBJECTS 来判断的。

```
    DisguisedPtr<objc_object> disguised{(objc_object *)object};
    ObjcAssociation association{policy, value};
    // retain the new value (if any) outside the lock. 在加锁之前保留新值(如果有)。
    association.acquireValue();
```

>初始化 DisguisedPtr <objc_object>, ObjcAssociation ; 调用acquireValue() 获得 value 

```
{
        AssociationsManager manager;
        AssociationsHashMap &associations(manager.get()); 获取HashMap

        if (value) { value 有值
            
            auto refs_result = associations.try_emplace(disguised, ObjectAssociationMap{});
            if (refs_result.second) { 设置过关联对象
                /* it's the first association we make */
                object->setHasAssociatedObjects();
            }

            /* establish or replace the association */
            新建或替换 association
            auto &refs = refs_result.first->second;
            auto result = refs.try_emplace(key, std::move(association));
            if (!result.second) {
                association.swap(result.first->second);
            }
        } else { 值不存在 直接檫除单个关联对象 erase()
            auto refs_it = associations.find(disguised);
            if (refs_it != associations.end()) {
                auto &refs = refs_it->second;
                auto it = refs.find(key);
                if (it != refs.end()) {
                    association.swap(it->second);
                    refs.erase(it);
                    if (refs.size() == 0) {
                        associations.erase(refs_it);

                    }
                }
            }
        }
    }
```
```
    // release the old value (outside of the lock).
    association.releaseHeldValue();
}
```

>释放旧的值(在锁之外)。

***2.objc_getAssociatedObject***

```
id objc_getAssociatedObject(id object, const void *key)
{
    return _object_get_associative_reference(object, key);
}
```

>可以看到，跟 objc_setAssociatedObject 一样，objc_getAssociatedObject 这里又包裹了一层，其实现为 _object_get_associative_reference，而这个方法相比于上一节的 _object_set_associative_reference 要简单一些，我们就直接贴出完整的代码

```
id _object_get_associative_reference(id object, const void *key)
{
    ObjcAssociation association{};

    {
        AssociationsManager manager;
        AssociationsHashMap &associations(manager.get());
        AssociationsHashMap::iterator i = associations.find((objc_object *)object);
        if (i != associations.end()) {
            ObjectAssociationMap &refs = i->second;
            ObjectAssociationMap::iterator j = refs.find(key);
            if (j != refs.end()) {
                association = j->second;
                association.retainReturnedValue();
            }
        }
    }

    return association.autoreleaseReturnedValue();
}
```

- 1.先初始化一个空的value，以及一个策略为 OBJC_ASSOCIATION_ASSIGN 的 policy
- 2.初始化一个 AssociationsManager 关联对象管理类，接着拿到AssociationsHashMap对象，这个对象在AssociationsManager底层是静态的
- 3.然后以 DISGUISE(object)按位取反之后的结果为键去查询 AssociationsHashMap
- 4.如果在 AssociationsHashMap 中查到了，接着以 key 为键去 ObjectAssociationMap 中查询 ObjcAssociation,如果在 ObjectAssociationMap 中查询到了 ObjcAssociation，则把值和策略赋值给方法入口声明的两个临时变量，然后判断获取到的关联对象的策略是否为 OBJC_ASSOCIATION_GETTER_RETAIN，如果是的话，需要对关联值进行 retain 操作
- 5.最后判断如果关联值是否存在且策略为 OBJC_ASSOCIATION_GETTER_AUTORELEASE，是的话就需要调用 objc_autorelease 来释放关联值
- 6.最后返回关联值

***3. objc_removeAssociatedObjects***

objc_removeAssociatedObjects 是用来删除被关联对象的所有关联

```
// Unlike setting/getting an associated reference,
// this function is performance sensitive because of
// raw isa objects (such as OS Objects) that can't track
// whether they have associated objects.
void
_object_remove_assocations(id object)
{
    ObjectAssociationMap refs{};

    {
        AssociationsManager manager;
        AssociationsHashMap &associations(manager.get());
        AssociationsHashMap::iterator i = associations.find((objc_object *)object);
        if (i != associations.end()) {
            refs.swap(i->second);
            associations.erase(i);
        }
    }

    // release everything (outside of the lock).
    for (auto &i: refs) {
        i.second.releaseHeldValue();
    }
}
```

- 找到传入关联对象的AssociationsHashMap 调用erase() 函数檫除关联值； 
- 调用releaseHeldValue()把关联对象从关联管理类中释放


**总结**

runtime 全局维护一个 AssociationsManager 管理类存储了一个静态的哈希表 AssociationsHashMap，这个哈希表存储的是以对象ISA指针运算后的值为键，以该对象所有的关联对象为值，而对象所有的关联对象又是以 ObjectAssociationMap 来存储的；
ObjectAssociationMap 存储结构为 key 为键，ObjcAssociation 为值；
快速判断一个对象是否存在关联对象，可以直接取对象 isa 的 has_assoc；


注意：

- 关联对象技术可以间接的实现为不能添加成员变量的类添加属性，但是weak修饰的属性是不能够使用关联对象技术的。因为系统在设计之初就没有设定weak相关的策略。
- 对象禁用掉了关键引用，就无法添加关联对象了

面试题:

为什么关联对象没有weak策略 ？

从策略设定分析:策略给出了基本数据类型和强指针属性相关的关联政策，基本数据类型的内存释放由系统管理，强指针的释放在ARC环境也不需要程序员管理；weak虽然同样不需要程序员管理但是确实由全局的sidetables集中管理的，如果支持了weak那是不是要在两个地方处理weak 当weak指针指向的对象释放的时候，很明显底层的dealloc没有这样的逻辑

如何自己模拟实现一个weak关联策略?

可以考虑用OBJC_ASSOCIATION_ASSIGN的策略来实现weak,但是assign不会在对象释放后自动置为nil 所以需要手动实现这个逻辑

```
/// 设置关联对象不支持weak的方式
/// @param object 宿主对象
/// @param key 关联key
/// @param value 关联的对象
extern void objc_setWeakAssociatedObject(id _Nonnull object, const void * _Nonnull key, id _Nullable value);

void objc_setWeakAssociatedObject(id _Nonnull object, const void * _Nonnull key, id _Nullable value) {
    if (value) {
        //__weak typeof(object) weakObj = object;
        //给对象添加的释放方法回调 hc_doSthWhenDeallocWithBlock
        [value hc_doSthWhenDeallocWithBlock:^(NSObject *__unsafe_unretained  _Nonnull target) {
            objc_setAssociatedObject(object, key, nil, OBJC_ASSOCIATION_ASSIGN); // clear association
        }];
    }
    objc_setAssociatedObject(object, key, value, OBJC_ASSOCIATION_ASSIGN); // call system imp
}
```

这里实现细节就是在关联对象释放的时候，调用objc_setAssociatedObject(object, key, nil, OBJC_ASSOCIATION_ASSIGN)这样就把宿主对象的该key的关联对象清除了，外部读这个key的关联对象就是nil

测试：

```
- (void)testWeakCase {
    // 如果关联对象也支持weak这种特性就好了，关联的对象释放了，自动置空，宿主对象再次获取拿到的是个nil
    static char kTestWeakKey;
    {
        {
            UILabel *associatedLabel = [UILabel new];
            objc_setWeakAssociatedObject(self, &kTestWeakKey, associatedLabel);
            //objc_setAssociatedObject(self, &kTestWeakKey, associatedLabel, OBJC_ASSOCIATION_ASSIGN);
            //objc_setAssociatedObject(self, &kTestWeakKey, nil, OBJC_ASSOCIATION_ASSIGN);
        }
        UILabel *label = objc_getAssociatedObject(self, &kTestWeakKey);
        NSLog(@"label = %@", label); // 输出结果：null 符合预期
    }
}
```



