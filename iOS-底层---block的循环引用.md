
##什么是循环引用 ？

循环引用就是两个对象互相持有。

>代码示例

```
- (void)test
{
     self.block = ^{
      NSLog(@"age is %d", self.age);
     };
}

```

![QQ20200324-175303@2x.png](https://upload-images.jianshu.io/upload_images/4068785-2d5da3a247eb09fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

##如何解决循环引用问题？

>思路：让两个强引用中的一个变成弱引用即可

##解决ARC环境下的循环引用问题

>用 __weak、__unsafe_unretained修饰

__weak：不会产生强引用，安全由runtime处理；推荐使用

__unsafe_unretained：不会产生强引用，不安全 ；不推荐

>两者本质有什么区别 ？

__weak 和 __unsafe_unretained 都是弱引用指针。

区别是:

__weak 指向的对象销毁时，会自动让指针置为nil。

__unsafe_unretained 是不安全的 ，指向的对象销毁时，ARC并不会对它做任何处理，这时__unsafe_unretained中存储着一个被释放的对象的地址。
如果这个时候刚好向__unsafe_unretained 指针指向的对象发消息，那就会造成Crash.
也就是常见的悬垂指针（Thread 1: EXC_BAD_ACCESS(code=1,address=0x228a2fa5c578)）如下图

![image](https://upload-images.jianshu.io/upload_images/4068785-91662f333c991d83.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


> 用__block修饰，有可能会存在内存泄漏；不推荐

__block : copy函数内部调用_Block_object_assign函数时会根据被修饰的对象的强弱引用情况对其进行强弱引用

缺点是：必须调用block,且必须要置空对象；假如永远都没有机会执行block，就意味着会有内存泄漏；

```
        1. __block修饰
        __block XYHPerson *person = [[XYHPerson alloc] init];        
        person.age = 10;
        person.block = [^{
            NSLog(@"age is %d", person.age);
            3.置空操作
            person = nil; 
         }];
        2. 调用block
        person.block();

```

###图解

![QQ20200324-194625@2x.png](https://upload-images.jianshu.io/upload_images/4068785-678254533af78eac.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


##解决MRC环境下的循环引用问题

了解：MRC环境下是不支持使用__weak的

>用 __unsafe_unretained 修饰, MRC环境内存是需要手动管理，所以不存在不安全，可以使用 

```

         __unsafe_unretained XYHPerson *person = [[XYHPerson alloc] init];
                
        person.age = 10;
        person.block = [^{
            NSLog(@"age is %d", person.age);
        } copy];

        [person release];

```

> 用 __block 修饰 ，推荐使用

```

        __block  XYHPerson *person = [[XYHPerson alloc] init];
                
        person.age = 10;
        person.block = [^{
            NSLog(@"age is %d", person.age);
        } copy];

        [person release];

```

##使用__block的原因是基于MRC是不会对修饰的对象产生强引用，就是说一直都是弱引用；

###图解

![QQ20200324-200925@2x.png](https://upload-images.jianshu.io/upload_images/4068785-5ea349a961db29a7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

##疑问

>1. 声明block属性时，用strong和copy有区别吗 ？

####这个要看在什么环境下 
ARC环境基本上没区别，都可以达到把block复制一份到堆空间的目的，但相对来说copy更直接一点，strong是内部对block做了copy操作；有意思的是在ARC是用retain修饰block跟copy、strong一样的效果，不过一般没人这样用

纯MRC环境就有区别，由于MRC环境是需要自己手动管理内存，copy会把block拷贝到堆上，retain不会 ，纯MRC环境时代没有strong修饰符 所以谈strong没有意思；但随着ARC的到来现在手动设置MRC是可以使用strong的

最新研究发现手动设置MRC、ARC环境声明block属性时，用strong、copy没区别 都会自动copy

>2. 为什么在使用的时候会在外部使用 __weak 修饰后在block内部会还使用__strong 修饰呢 ？

```
 __weak typeof(self) weakSelf = self;
    self.block = ^{
        __strong typeof(weakSelf) myself = weakSelf;
        NSLog(@"age is %d", myself->_age);
    };
```

使用__strong的原因：

- 解决`使用弱指针访问成员变量报错`，无法通过编译问题(弱指针访问成员变量编译器会认为不安全，弱指针引用的对象可能随时被释放，而block这里是无感知的，这很危险)；
- 使用强指针可以保证在执行完block之前，引用的不会被提前释放；


>3.  __block 和 block的内存管理有什么不同和联系 ？

- 联系：block内部需要访问外部变量时为了避免循环引用使用__block来修饰变量

- 需要进行内存管理的时机不同：
__block 的内存管理：当block内存在堆空间，且用__block修饰了block内部需要访问的变量时
   block 的内存管理：防止循环引用时

- 内存管理的手段不同
block : 使用修饰符修饰变量(如 __weak 、__block、__unsafe_unretained)
__block ：调用_Block_object_assign函数对__block变量形成强引用（retain）；调用_Block_object_dispose函数自动释放引用的__block变量（release）

>block造成内存泄漏的原因 ?

block的循环引用，循环引用就可能会导致内存无法释放，内存一直无法释放就会导致内存泄漏。