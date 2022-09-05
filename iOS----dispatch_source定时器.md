
> 直接上代码：

XYHTimer.h

```

///  返回一个定时器标识
/// @param task block任务
/// @param start 开始时间
/// @param interval 定时间隔
/// @param repeats 是否重复执行
/// @param async 是否异步执行
+ (NSString *)execTask:(void(^)(void))task
           start:(NSTimeInterval)start
        interval:(NSTimeInterval)interval
         repeats:(BOOL)repeats
           async:(BOOL)async;

///  返回一个定时器标识
/// @param target 目标对象
/// @param selector 方法选择器
/// @param start 开始时间
/// @param interval 定时间隔
/// @param repeats 是否重复执行
/// @param async 是否异步执行
+ (NSString *)execTask:(id)target
              selector:(SEL)selector
                 start:(NSTimeInterval)start
              interval:(NSTimeInterval)interval
               repeats:(BOOL)repeats
                 async:(BOOL)async;

/// GCD定时任务取消
/// @param name 定时任务标识ID
+ (void)cancelTask:(NSString *)name;

```

XYHTimer.m

```

static NSMutableDictionary *timers_;
dispatch_semaphore_t semaphore_;
+ (void)initialize
{
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        timers_ = [NSMutableDictionary dictionary];
        semaphore_ = dispatch_semaphore_create(1);
    });
}

+ (NSString *)execTask:(void (^)(void))task start:(NSTimeInterval)start interval:(NSTimeInterval)interval repeats:(BOOL)repeats async:(BOOL)async
{
    if (!task || start < 0 || (interval <= 0 && repeats)) return nil;
    
    // 队列
    dispatch_queue_t queue = async ? dispatch_get_global_queue(0, 0) : dispatch_get_main_queue();
    
    // 创建定时器
    dispatch_source_t timer = dispatch_source_create(DISPATCH_SOURCE_TYPE_TIMER, 0, 0, queue);
    
    // 设置时间
    dispatch_source_set_timer(timer,
                              dispatch_time(DISPATCH_TIME_NOW, start * NSEC_PER_SEC),
                              interval * NSEC_PER_SEC, 0);
    /**
     有可能会出现多条线程来操作字典，为了保证同一时间只能有一条线程来操作字典；这里使用信号量加锁的方式
     */
    //信号量减一
    dispatch_semaphore_wait(semaphore_, DISPATCH_TIME_FOREVER);
    
    // 定时器的唯一标识
    NSString *name = [NSString stringWithFormat:@"%zd", timers_.count];
    // 存放到字典中
    timers_[name] = timer;
    
    //信号量加一
    dispatch_semaphore_signal(semaphore_);
    
    // 设置回调
    dispatch_source_set_event_handler(timer, ^{
        task();
        
        if (!repeats) { // 不重复的任务,直接取消定时器
            [self cancelTask:name];
        }
    });
    
    // 启动定时器
    dispatch_resume(timer);
    
    return name;
}

+ (NSString *)execTask:(id)target selector:(SEL)selector start:(NSTimeInterval)start interval:(NSTimeInterval)interval repeats:(BOOL)repeats async:(BOOL)async
{
    if (!target || !selector) return nil;
    
    return [self execTask:^{
        if ([target respondsToSelector:selector]) {
//去掉警告 这里的“”内是警告信息，需要开发者手动修改；这个信息可以在Xcode警告中找到的[-W***-xxx]
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Warc-performSelector-leaks"
            //被警告的代码
            [target performSelector:selector];
            
#pragma clang diagnostic pop
            
        }
    } start:start interval:interval repeats:repeats async:async];
}

+ (void)cancelTask:(NSString *)name
{
    if (name.length == 0) return;
    
    //信号量减一
    dispatch_semaphore_wait(semaphore_, DISPATCH_TIME_FOREVER);
    
    dispatch_source_t timer = timers_[name];
    
    if (timer) {
        //取消定时器
        dispatch_source_cancel(timer);
        //把定时器从字典中移除
        [timers_ removeObjectForKey:name];
    }
    
    //信号量加一
    dispatch_semaphore_signal(semaphore_);
    
}

```



[iOS 消除代码警告](https://www.jianshu.com/p/69864926152a)


```
```