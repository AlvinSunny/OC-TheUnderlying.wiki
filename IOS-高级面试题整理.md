
>1. 有如下代码图1，请问执行该方法时会出现什么结果？为什么 ？

![图一](https://upload-images.jianshu.io/upload_images/4068785-28e62cdadf520dbc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

执行到15行直接`crash` . 原因：`dealloc`方法是在一个对象的`retainCount`为`0`的时候调用的，这个时候该对象只有两种状态：`已经被释放` 或者 `正在被释放`。此时让一个弱指针指向它，这不被允许会直接造成`crash`    

`Thread 1: signal SIGABRT`

![原因](https://upload-images.jianshu.io/upload_images/4068785-3483b9fccf9f8c79.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

`dealloc` 的官方解释中就明确表示：
**这个方法来处理对象实例变量以外的资源。而self就是当前实例。**

>2.` __weak` 和 `__unsafe_unretained` 的区别是什么 ？

`__weak` 和 `__unsafe_unretained`都是弱引用指针,用来修饰OC对象

区别是:

`__weak` 指向的对象销毁时，会自动让指针置为`nil`。
`__unsafe_unretained` 是不安全的 ，指向的对象销毁时，`ARC`并不会对它做任何处理，这时`__unsafe_unretained`中存储着一个被释放的对象的地址。
如果这个时候刚好向`__unsafe_unretained`指针指向的对象发消息，那就会造成`Crash`.
也就是常见的野指针（`Thread 1: EXC_BAD_ACCESS(code=1,address=0x228a2fa5c578)`）如下图

![EXC_BAD_ACCESS](https://upload-images.jianshu.io/upload_images/4068785-91662f333c991d83.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

>3. `__weak` 和 `weak`

`__weak`用于修饰指针变量,`weak`用于属性声明`OC对象`  
`__weak` 指向的对象销毁时，会自动让指针置为`nil`；`weak`指向的对象一旦释放了，`ARC`会及时通过运行时从该对象的`弱引用表`(散列表)中找到`weak指针`并移除。

>4. 如下代码会触发`dealloc`吗 ？为什么 ？

![第一题](https://upload-images.jianshu.io/upload_images/4068785-d7d21fa61cd97881.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

不会。oc对象的内存管理是`runtime`通过引用计数管理的 `retainCount` 等于 0 时触发 `dealloc` ，而以上代码中初始化`retainCount = 1`, 因为 `addSubview:` 方法会对添加的视图形成强引用`retainCount` 加一 r ,这时`deallocV`被当前控制的`view`持有。 之后执行 `deallocV=nil`  会使retainCount减一 , 这时执行结束 deallocV的retainCount为 1 。所以将一个空指针( `nil` )赋值给它并不会触发dealloc方法。

####内存表现

![image](https://upload-images.jianshu.io/upload_images/4068785-5aa43b4a89acc022.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

####通过预编译对 deallicV = nil 的分析

![image](https://upload-images.jianshu.io/upload_images/4068785-c50aa1e5c9f921e3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

>可以看到，nil 被预处理成了 (void *)0 ；那么 (void *)0 又是什么呢？
回去查查 c 语言的语法，可以知道  `void *` 其实是万能指针，就相当于 OC 的 `id` 类型；所以 (void *)0 其实就是把整数 `0`强制类型转换为`指针类型`（因为对象 `deallocV` 是一个指针，如果不强制类型转换虽然不会报错但是从概念上类型是不匹配的），其实它的本质还是 0 ，所以用于逻辑判断的时候它都是假。
所以可以知道其实 `deallicV = nil`; 时的 deallicV 就是一个指向 0 地址的指针了 。
这里我们知道了 nil 被预处理成了 `(void *)0` ，所以可以推测其实 nil 是一个宏，它的实际内容就是  `(void *)0` ；谈到宏，这里可以给大家普及一下我们常用的 `YES` 和 `NO` 在 `OC` 中其实也是宏定义， `YES` 是 1, `NO` 是 0 

附：

[dealloc的底层实现](https://www.jianshu.com/p/5aee2e571f6b)
[iOS中nil 、NULL、 Nil 、NSNull](https://www.jianshu.com/p/355aec97413c)
[剖析nil的内部实现及对nil发送消息的底层原理](https://www.jianshu.com/p/1840030da00f)

**关于 addSubview:**

![image](https://upload-images.jianshu.io/upload_images/4068785-4d5f6b01de9b2ea2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

addSubview 方法底层维护了一个subviews表，对添加到视图上的子视图形成强引用。

####疑问:

**1. 如果不是一个view，是一个继承自NSObject的类呢 ？如上情况赋值为nil，会不会触发 dealloc ？**如下图

![image](https://upload-images.jianshu.io/upload_images/4068785-aadd32f09c0333f3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**会触发 dealloc 方法。因为当self.obj指向空指针时 XYHObject 就没有强引用了，retainCount 就等于0 ,会被释放。**

![image](https://upload-images.jianshu.io/upload_images/4068785-a0ee249eabb98792.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**2. 为什么给 nil 发送 "xxx" 消息 不会引起crash呢 ？
   因为在消息发送的底层实现中runtime加入了空指针校验。**

![image](https://upload-images.jianshu.io/upload_images/4068785-56762ea66972ddff.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


>5. 如何实现一个图片加载框架（包括图片下载、缓存时效、加载）？

借鉴SDWebImage的思路：

![SDWebImage](https://upload-images.jianshu.io/upload_images/4068785-a7657796a8baf5ff.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- URl作为key被存储时会对获取其absoluteString字符串存储
absoluteString ：获得URL的绝对字符串 ，`RFC 1808`中给出的算法

1）当我门需要获取网络图片的时候，我们首先需要的便是URL，获得URL后我们`SDWebImage`实现的并不是直接去请求网路，而是检查图片缓存中有没有和URl相关的图片，如果有则直接返回`image`，如果没有则进行下一步。

2）当图片缓存中没有图片时，`SDWebImage`依旧不会直从网络上获取，而是检查沙盒中是否存在图片，如果存在，则把沙盒中对应的图片存进image缓存中，然后按着第一步的判断进行。

3）如果沙盒中也不存在，则显示占位图，然后根据图片的下载队列缓存判断是否正在下载，如果下载则等待，避免二次下载。如果不存在就创建下载队列，下载完毕后将下载操作从队列中清除，并且将`image`存入图片缓存中。

4）刷新UI（当然根据实际情况操作）将`image`存入沙盒缓存。

5) 再次打开程序时，会检查沙盒中有没有该图片如果有则直接返回`image`，如果没有则进行下一步

6）当内存警告即时释放缓存

- 框架设计：
构成： Manager、内存缓存、磁盘缓存、网络下载、Code Manager、图片解码 、图片解压缩
图片的存储是以图片的单向 hash 值为 Key
- 内存设计需要考虑的问题
存储的 Size 因为内存的空间有限，我们针对不同尺寸的图片，给出不同的方案
10K以下的50个 、100Kb以下的20个 、100kb以上的10个
- 淘汰的策略
内存的淘汰策略 采取 LRU(最近最少使用算法) 触发淘汰策略的时机有三种
1.定期检查(不建议，耗性能)
2.提高检查触发频率(一定要注意开销)
  1>.前后台切换的时候  2>.每次读写的时候
- 磁盘设计需要考虑的问题
 存储方式
大小限制(有固定的大小)
移除策略(可以设置为7天或者15天)
- 网络设计需要考虑的问题
图片请求的最大并发量 
请求超时策略
请求优先级
- 图片解码
应用 策略模式，针对 jpg、png、gif 等不同的图片格式进行解码
图片解码的时机:在子线程 图片刚下载完时 ;在 子线程 刚从磁盘读取完时
- 避免在主线程解压缩、解码，避免卡顿

>6. `JavaScriptCore`是做什么用的，客户端使用它可实现什么功能？

`JavaScriptCore`全称 `JavaScriptCore.framework`. 是用与`原生`和`JS交互`的iOS框架，但自从`Xcode 8`发布引入了`WKWebView`之后就不在需要依赖JavaScriptCore进行交互了，简单的说就是先`注册约定好`的方法，然后再调用就可以实现原生和JS的交互。

>7. 当进入一个页面时添加任务到后台线程，例如下面的代码片段图2，在页面退出时，假如队列中只执行到第三个任务，如何取消还没有执行的任务呢 ？

![图二](https://upload-images.jianshu.io/upload_images/4068785-191adddb4f5e28cc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

正常情况下，GCD的任务一旦开始执行时无法停止的，但是我们可以设置一个停止的标记，当我们需要停止已经执行的任务时，可以根据标记直接`return`；

就比如这样：

![答案](https://upload-images.jianshu.io/upload_images/4068785-9237ceb31a1556cc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

>8. 有如下代码图3，请问:NSLog输出结果是什么 ？这条语句在那条线程执行 ？为什么 ？

![图3](https://upload-images.jianshu.io/upload_images/4068785-48097a654ec9a48d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

输出结果是 `jdll` ，在主线程中执行；`main函数`本身就是在`主线程`，在主线程中调用 GCD函数--> `dispatch_sync` 是同步操作不会开启新的线程，所以在主线程。输出`jdll` 是因为`block的捕获机制`，block代码块在运行时会动态对内部使用的变量按类型进行区分是否要对其铺获并保存下来，以此来确保在被调用的时候执行内部的代码时不会出现变量被提前释放的问题而引起`Crash` 。

>关于block的铺获机制：
- 局部变量
    `auto`变量会被捕获，访问方式是值传递 （
`block`内部会专门新增一个成员来存储auto变量的值，block运行时会访问这个新增的成员）
    `static`变量 会被捕获，访问方式是指针传递（问题：这种方式到底算不算捕获？）

 - 全局变量 不会捕获，会直接去访问

可以看到只要是在block内部访问局部变量，那么block就会捕获这个变量，区别在于如果是自动变量是捕获它的值，而静态变量是捕获它的指针指向的内存地址，如果block内部访问的是全局变量，block就不会捕获这个变量（无论是静态还是非静态全局变量）
那么block为什么要采用这种做法呢？为什么局部变量就需要捕获，全局变量就不用？
保证正常的访问，就相当于要达到跨函数访问变量这种效果，所以block就会采用捕获局部变量这种方式来保证程序正常运行。

>9. 客户端在解析服务端所下发的数据时，例如下面的代码片段：图4；可能`@"sku"`字段并不存在，sku对象将为nil, 执行[array  addObject:sku]时将会抛出异常导致Crash,项目中可能很多模块存在类似这样的问题，请从全局考虑，如何进行异常保护？

![图4](https://upload-images.jianshu.io/upload_images/4068785-6a3655e643c8db75.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如上述的`Crash`情况会在不经意的时候发生，特别是当项目已经上线用户在使用过程中突然间crash是一件很不友好的事情。我的解决办法是crash拦截提示用户加日志上报来处理这样的问题。但是不是拦截了crash的情况就万事大吉了，在编写代码的时候还是要注意尽量避免出现crash的情况。

具体来说分两步：
###1 . crash拦截提示用户。
1\. crash拦截可以使用runtime的API做方法交换来实现（黑魔法），也可以错误处理函数--NSSetUncaughtExceptionHandler(); 来完成异常的铺获，
2\.  收集堆栈信息--> #include   <execinfo.h>
  - 用`backtrace()` 获取当前线程的调用堆栈
  - 用 `backtrace_symbols()`  将从backtrace函数获取的信息转化为一个字符串数组.
   获取的信息 包括：函数名、偏移地址、实际返回地址

###2 . 获取`crash`日志上报 便于及时的发现解决问题。
   1. 在控制台输出错误信息；
   2.谈框提示用户操作出现问题，建议退出再次进入。
   3. 把crash信息上报到服务器如果集成了Bugly 也可以上传到 Bugly，便于及时修复出现的问题。

>10. 如何实现多点触控 ？

在开发中默认是不支持多点触控的，这样很可能会引起主线程的死锁。但是如果真的需要同时接收多个点击事件可以把这两个属性`multipleTouchEnabled`、`exclusiveTouch`设置为`YES`。

![image](https://upload-images.jianshu.io/upload_images/4068785-9dac604d8008ce2e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

>11. 内联函数：`static inline` 和 `extern inline` 的含义是什么 ？

linux之父linus说过 "static inline" means "we have to have this function, if you use it, but don't inline it, then make a static version of it in this compilation unit". "extern inline" means "I actually _have_ an extern for this function, but if you want to inline it, here's the inline-version".

英语不好的同学肯定是：我是谁，我在哪 ？哈哈哈直接进入回答环节吧：

- `extern inline`表示该函数是已声明过的了.由于函数本身可以声明多次,所以`extern`对函数的影响仅仅把函数的隐藏属性显式化了.

- `extern` 对于非函数的对象是有用的,因为对象声明时会带来内存的分配,而用 `extern` 就表示该对象已经声明过了,不用再分配内存.

- `static`是以前C的用法.目的是让该关键字标识的函数只在本地文件可见,同一个程序的其它文件是不可见该函数的.换句话说,就算你其它文件里包含了同名同参数表的函数定义的话,也是不会引起函数重复定义的错误的.因为static是仅在当前文件可见.
- 关于`inline函数`,你说的大部分的都 是对的.我来给你总结一下吧.
inline函数仅仅是一个建议,对编译器的建议,所以最后能否真正内联,看编译器的意思,它如果认为你的函数不复杂,能在调用点展开,就会真正内联,并不是说声明了内联就会内联,你声明内联只是一个建议而已.

其次,因为内联函数要在调用点展开,所以编译器必须随处可见内联函数的定义,要不然,就成了非内联函数的调用了.所以,这要求你的每个调用了内联函数的文件都出现了该内联函数的定义,因此,将内联函数放在头文件里实现是合适的,省却你为每个文件实现一次的麻烦.而你所以声明跟定义要一致,其实是指,如果你在每个文件里都实现一次该内联函数的话,那么,你最好保证每个定义都是一样的,否则,将会引起未定义的行为,即是说,如果不是每个文件里的定义都一样,那么,编译器展开的是哪一个,那要看具体的编译器而定.所以,最好将内联函数定义放在头文件中.

而类中的成员函数缺省都是内联的,如果你在类定义时就在类内给出函数,那当然最好.如果你在类中未给出成员函数定义,而你又想内联该函数的话,那在类外要加上inline,否则就认为不是内联的.而且刚说了,内联函数最好放在头文件内,所以最好在类定义的头文件里把类的内联函数都实现了.

而你说的将声明与实现分开,其实是不会编译出错的,反正我写那么多程序都没试过.将声明与定义分开的话,这样的后果会带来编译器并不随处可见该函数定义,所以,只能在你实现定义的那个文件里,将该函数看成内联(如果可以内联的话),在其它文件,仍看成是普通函数.

看到这里,我想你应该明白了.那么声明时加`inline`,  实现时要不要加inline呢?呵呵,留给 zj 思考吧.

呵呵,你看的还是英文版的哦.你理解的不是这样,放在头文件中不是只存在一个定义,而是只要包含了该头文件的程序文本文件都存在了这个定义.而inline函数是可以被重复定义的,在C++中,常量对象跟内联函数都是可以多次定义的.

你要把函数那章都看完就会明白.
我先假设你的函数符合内联的条件.

在声明是加inline,定义时不加,则要求编译器编译时,能看到inline的声明,而且在展开点看到该定义,这样,就将其视为内联函数.

如果你声明没有`inline`,却在定义时`inline`了.这时,如果其它要调用该函数的文件看到了它的声明,就认为该函数不是内联的,所以,到了调用处,转到该函数实现的地方,却意外地看到了`inline`声明,这时,会导致链接出错.若要改正的话,就要让调用该函数的文件也看到有`inline`的定义,而不是在调用时才看到.你可以在每个文件都加上有`inline`的定义.(如果不加inline,则会出现重复定义的错误,因为内联函数才可以被重复定义).或者另一种修改方法,你将定义时的inline去掉,这样就成为普通函数,链接不会出错.如果是前一种改法,仍是内联的,因为符合了看到了inline且随处可见其定义的条件.

如果你将声明跟定义都放在同一个头文件,而在声明时不内联,在实现时内联,这样编译器也是将该函数内联(符合两个条件,看到inline的声明(虽然是在定义时),随处可见其定义).

总结:  只要编译器看到有`inline`出现,而且定义随处可见,就能将函数内联
(上边已假设你的函数足够简单可以内联),而不必管是定义还是声明加`inline`的问题.

所以,为了方便,将内联函数直接声明时就定义,放在头文件中.这样其它文件包含了该头文件,就在每个文件都出现了内联函数的定义.就可以内联了.

类的成员函数也一样.只不过,类的成员函数缺省都是内联的,前提是你要在类定义时提供成员函数定义.如果在类定义时不提供函数定义,则要在类外边加上inline,否则将视为普通函数.

关于这些,你看了`C++primer`有关函数那章自然会明白的.
太长了根本看不下去。。。。。  好吧 通俗来说呢是这样的：

- `inline`  该关键字标识的函数会建议编译器把此函数编译成内联函数

- `static`  该关键字标识的函数会告诉编译器此函数只在本地文件可见,同一个程序的其它文件是不可见该函数的.

- `extern` 该关键字标识的函数会告诉编译器把函数的隐藏属性显式化

所以：
- static  inline 关键字标识的函数就表示：建议编译器声明一个只在本地文件可见,同一个程序的其它文件是不可见的内联函数。
- extern inline 关键字标识的函数就表示：建议编译器声明一个的把隐藏属性显示的内联函数。

>12. 一个已经上架的APP，某一天因为误操作删除了 `developer.apple` 的发布证书、`Bundle identifier` 以及跟这个APP相关的所有信息，会怎么样 ？有什么补救办法吗 ？

证书相关信息在打包时就已经被加入进ipa包中；

-  1.$99个人证书上架后被删除发布证书或者Provisioning Profiles文件

现象：app可以正常打开，但是尽量不要去删。。。 

-  2.$99个人证书上架前审核时被删除发布证书或者Provisioning Profiles文件

现象：呵呵。。你删他干啥

-   3.$99个人证书上架后被删除推送（PUSH）证书或者Provisioning Profiles文件

现象：app可以正常打开使用，推送失效

-  4.$299企业级被删除发布证书或者profile文件

现象：所有已经安装的app不能打开，会闪退（有人说能打开。。。），在线itms-services协议不能安装

解决办法：只能是重新生成证书或者pp文件重新打包所有线上app发布了。。。还有就是可以写离职申请了。。。

>13.  @public、@private 、@protected、@package 关键字的区别是什么 ？

`@public`: 公共的, 修饰的实例变量可以被在任何地方访问。
`@private`: 私有的,修饰的实例变量只能在声明它的类中访问。。
`@protected`  受保护的；修饰的实例变量只能被声明它的类访问和子类访问。
`@package`    主要是用于框架类，使用`@private`太限制，使用`@protected`或者`@public`又太开放，就使用这个吧.

>14.  动态库和静态库的区别 ？

动态库和静态库, 都属于库的一种。
静态库和动态库是相对编译期和运行期的：
静态库在程序编译时会被链接到目标代码中，程序运行时将不再需要修改静态库；
动态库在程序编译时并不会被链接到目标代码中，只是在程序运行时才被载入，因为在程序运行时期间还需要动态库的存在。

**不同点:**
静态库在链接时，会被完整的复制到可执行文件中，如果多个App都使用了同一个静态库，那么每个App都会拷贝一份，缺点是浪费内存。类似于定义一个基本变量，使用该基本变量是是新复制了一份数据，而不是原来定义的；

动态库不会复制，只有一份，程序运行时动态加载到内存中，系统只会加载一次，多个程序共用一份，节约了内存。类似于使用变量的内存地址一样，使用的是同一个变量；

**共同点：**
静态库和动态库都是闭源库，只能拿来满足某个功能的使用，不会暴露内部具体的代码信息

>15.  nonatomic 与 atomic 区别，atomic是绝对线程安全吗 ？常用的锁有那些？

`nonatomic` 是非原子锁，`atomic` 是原子锁，atomic 比nonatomic要安全。 `atomic` 并不是绝对的线程安全，因为这只能够保证在同时对setter和getter方法内部实现加锁，如果在外部对其同时多条线程访问，就无法保证安全

>16.  release和free()的区别 ？

 `free()`是C标准库里面的一个函数。它可以立即释放内存。
`release`是NSobject协议中的一个方法。它不会立即释放内存，它只是减少对象的一个引用计数。一直到它检测到0，然后调用`-dealloc()`。

>17. 字典原理是什么 ？

 `NSDictionary`（字典）是使用`Hash`表来实现`key`和`value`之间的映射和存储的
```
方法：- (void)setObject:(id)anObject forKey:(id)aKey;
```
`Objective-C`中的字典`NSDictionary`底层其实是一个`哈希表`

>18. 哈希表原理

散列表(`Hash table`,也叫哈希表)，是根据关键码值(`key` 、`value`)而直接进行访问的`数据结构`。也就说，它通过把关键码值映射到表中一个位置来访问记录，以加快查找的速度；这个映射函数叫做哈希(Hash)函数，存放记录的数组叫做哈希表
`举例` ：给定表 `M`，存储函数f(`key`), 对任意给定的关键字值key, 代表函数后若能得到包含该关键字的记录在表中的地址，则称表`M`为哈希(hash)表，函数 `f` (key) 为哈希(Hash)函数.
`哈希概念`：哈希表的本质是一个数组，数组中每一个元素称为一个箱子(`bin`)，箱子中存放的是`键值对`。

>19. 哈希存储过程

1.根据 `key`计算出它的哈希值 `h`。
2.假设箱子的个数为 `n`，那么这个键值对应该放在第 (h % n) 个箱子中。
3.如果该箱子中已经有了键值对，就使用开放寻址法或者拉链法解决冲突。
在使用拉链法解决哈希冲突时，每个箱子其实是一个链表，属于同一个箱子的所有键值对都会排列在链表中。
哈希表还有一个重要的属性: 负载因子(`load factor`)，它用来衡量哈希表的空/满程度，一定程度上也可以体现查询的效率，计算公式为:
`负载因子` = `总键值对数` / `箱子个数`
负载因子越大，意味着哈希表越满，越容易导致冲突，性能也就越低。因此，一般来说，当负载因子大于某个常数(可能是 `1`，或者 `0.75` 等)时，哈希表将`自动扩容`。

- 哈希表在自动扩容时，一般会创建两倍于原来个数的箱子，因此即使 key 的哈希值不变，对箱子个数取余的结果也会发生改变，因此所有键值对的存放位置都有可能发生改变，这个过程也称为重哈希(rehash)。

- 哈希表的扩容并不总是能够有效解决负载因子过大的问题。假设所有 key 的哈希值都一样，那么即使扩容以后他们的位置也不会变化。虽然负载因子会降低，但实际存储在每个箱子中的链表长度并不发生改变，因此也就不能提高哈希表的查询性能。

 - 基于以上总结，细心的朋友可能会发现哈希表的两个问题需要注意:
1.如果哈希表中本来箱子就比较多，扩容时需要重新哈希并移动数据，性能影响较大。
2.如果哈希函数设计不合理，哈希表在极端情况下会变成线性表，性能极低。

>20 block和函数指针的理解

**相似点:**

- `函数指针`和`Block`都可以实现回调的操作，声明上也很相似，实现上都可以看成是一个代码片段。
-  `函数指针类型`和 `Block类型`  都可以作为`变量`和`函数参数`的类型。（`typedef`定义别名之后，这个别名就是一个类型）

**不同点：**
- 函数指针只能指向预先定义好的函数代码块（可以是其他文件里面定义，通过函数参数动态传入的），函数地址是在编译链接时就已经确定好的。
- Block本质是Objective-C对象，是NSObject的子类，可以接收消息。
- 函数里面只能访问全局变量，而Block代码块不光能访问全局变量，还拥有当前栈内存和堆内存变量的可读性（当然通过`__block`访问指示符修饰的局部变量还可以在`block代码块`里面进行修改）。
- 从内存的角度看，函数指针只不过是指向代码区的一段可执行代码，而`block`实际上是程序运行过程中在栈内存动态创建的对象，可以向其发送`copy`消息将`block对象`拷贝到堆内存，以延长其生命周期。

>21 oc系统架构分几层？都是什么作用？介绍一下Foundation、UIkit

![image](https://upload-images.jianshu.io/upload_images/4068785-54af465236b8738e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

[iOS原生系统架构](https://www.jianshu.com/p/80a27d111605)


>22 OC中创建一个View,可以调用performSelector:吗 ？为什么可以

可以调用，该方法是<NSObject>协议中的方法，View是继承自基类的基类自动遵循这个协议。所以可以；

知道协议中有hash这个属性吗 ？能说说这个属性的作用吗 ？
知道，这个属性的作用是：返回一个可以用作哈希表结构中的表地址的整数。

>23 iOS中有用到哈希表的地方吗 ？如果有在哪里做简要说明

有用到的，从底层实现看在这些地方用到过；关联对象的存储、sideTable引用计数表和弱引用表、类的缓存列表

```
struct bucket_t {
cache_key_t  _key; //SEL作为key  如: _key --> @selecter(test)
IMP _imp;   //函数的内存地址       如: _imp --> test 方法的地址
}

struct cache_t {
struct bucket_t   *_buckets; //散列表
mask_t   _mask;   //散列表的长度减一；_mask的值是随着存储的增加会发生变化，当内存空间用完了就会扩容（变为原来空间的两倍），扩容后清空缓存，再来一遍
mask_t _occupied; //已经缓存的方法数量
}
```

>24 imageWithContentsOfFile:和imageNamed:方法的区别 

imageNamed 获取的图片会被缓存在内存中，再次读取速度快
imageWithContentsOfFile 获取的图片不会被缓存

imageNamed频繁的获取图片，缓存也就随之升高；这不是一个好消息。都知道内存过高会导致内存警告⚠️
imageWithContentsOfFile频繁的获取图片，不会引起内存问题

总结：

小图且不常用本地图片推荐使用`imageNamed`方式
大图或常用本地图片推荐`imageWithContentsOfFile`方式

>25 如何实现一个常驻线程

利用NSThread+runloop 来实现；
NSThread 在实际开发中比较常用到的场景就是去实现常驻线程。

![实现方法.png](https://upload-images.jianshu.io/upload_images/4068785-b862c106cde32daf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

>26 集合类对象如何实现深拷贝

对不可变的集合：copy是浅拷贝，mutablecopy是深拷贝
对可变的集合：copy和mutablecopy都是深拷贝
但是，对于集合对象的内容复制仅仅是对对象本身，但是对象的里面的元素还是指针复制。要想复制整个 集合对象，就要用集合深复制的方法，有两种:
(1)使用 initWithArray:copyItems:方法，将第二个参数设置为 YES 即可
(2)将集合对象进行归档(archive)然后解归档(unarchive)

>27 使用自动引用计数应遵循的原则 

- 不能使用`retain`、`release`、`retainCount`、`autorelease` 
- 不可以使用`NSAllocateObject`、`NSDeallocateObject`
- 必须遵守内存管理方法的命名规则
- 不需要显示的调用`dealloc`, 真的实现了也没事；但一定不要在此方法内部调用[super dealloc]和self.xxx 做事情这很危险
- 使用`@autoreleasePool`来代替`NSAutoreleasePool`
- 不可以使用区域`NSZone`
- 对象型变量不可以作为C语言的结构体成员。
- 显示转换`id`和`void*`

>28 下面代码输出结构是什么 ？

```
#import "person.h"
#import "Alvin.h"

@implementation person

+(void)load {
    
    [Alvin alvinRun];
    
}

@end

#import "Alvin.h"

@implementation Alvin

+ (void)alvinRun  {
    
    NSLog(@"%s",__func__);
    
}

+(void)load {
    
    NSLog(@"%s",__func__);

}

+(void)initialize {
    
    NSLog(@"%s",__func__);
}

@end

```

答：这个需要看编译顺序了
- 如果Alvin先被编译；那结果就是
+[Alvin load]
+[Alvin initialize]
+[Alvin alvinRun]
- 如果Alvin编译时在person之后，这时结果就是
+[Alvin initialize]
+[Alvin alvinRun]
+[Alvin load]

总结：+load方法和+initialize方法不一定就是load在前
