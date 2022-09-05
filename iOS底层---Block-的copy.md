>本文源自本人的学习记录整理与理解，其中参考阅读了部分优秀的博客和书籍，尽量以通俗简单的语句转述。引用到的地方如有遗漏或未能一一列举原文出处还望见谅与指出，另文章内容如有不妥之处还望指教，万分感谢 ！

在ARC环境下，编译器会根据情况自动将栈上的block复制到堆上；比如以下情况：
```
1. block作为函数的返回值时；//Mansory 框架中经常用到
2. 将block复制给强指针时；
3. block作为 Cocoa API中方法名，含有usingBlock的方法参数时；
4. block作为 GCD API的方法参数时；
5. block作为属性声明时；

MRC环境下的block属性修饰
@property (copy, nonatomic) void (^block) (void);
@property (strong, nonatomic) void (^block) (void);

建议写法
@property (copy, nonatomic) void (^block) (void);
注：MRC环境是不能使用retain修饰block属性的，因为block不会被拷贝到堆空间 这时就可能被提前释放，为了保证不被提前释放还是得进行copy才行 这样用retain就失去意义, 就是说用retain修饰block效果相当于assign

ARC环境下的block属性修饰
@property (strong, nonatomic) void (^block)(void);
@property (copy, nonatomic) void (^block) (void);
建议写法
@property (copy, nonatomic) void (^block) (void);

``` 

为什么声明一个block属性时，修饰要用copy呢 ？

block在创建的时候，它的内存是分配在栈上的，而不是在堆上。他本身的作于域是属于创建时候的作用域，一旦在创建时候的作用域外面调用block将导致程序崩溃。所以要把block拷贝（copy）到堆，所以说为了block属性声明和实际的操作一致，最好声明为copy。