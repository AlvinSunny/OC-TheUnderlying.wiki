通过命令行把 OC 代码转换成C++代码，可以看到NSObject是一个结构体，在初始化的时候会生成一个 isa 指针（指针在64位环境下占8个字节的存储空间），而 Class 是指向结构体的指针。

<img width="672" alt="image" src="https://user-images.githubusercontent.com/18325280/188321484-2b611c37-827b-4ee7-82f9-71ad98861845.png">


关于 alloc  和 init
alloc 方法非常的常见，每创建一个对象都离不开这个方法；那么它都做了什么呢 ？
当一个类调用 alloc 方法后，系统会为这个类在堆区域(heap)中分配一片内存空间，并且初始化出来一个实例对象（instance）。
 
<img width="690" alt="image" src="https://user-images.githubusercontent.com/18325280/188321395-fdf6e7b5-27d4-4e81-8b86-471ea7862a08.png">

注：所有的Objective-C对象都是分配在heap的，这个过程中最小分配16个字节出来，最大分配 256 个字节出来。 在OC最典型的内存分配与初始化就是这样的，如：NSObject*obj=[[NSObject alloc]init]; 但是如果需要更大的内存系统会换一种分配内存的方式进行分配。目前的这种方式可以认为是 nano_malloc

那么其他的分配方式是什么呢 ？

<img width="502" alt="image" src="https://user-images.githubusercontent.com/18325280/188321408-96a6bb6c-84e3-4e69-af99-0c37805ca419.png">

alloc 方法的底层实现是怎样的呢 ？

<img width="689" alt="image" src="https://user-images.githubusercontent.com/18325280/188321422-1c197d34-7c23-42cd-afa6-24dff2e207ec.png">

部分方法解释：

cls ->instanceSize : 获取cls成员需要的内存大小。

<img width="695" alt="image" src="https://user-images.githubusercontent.com/18325280/188321430-459e5d0e-472d-4ae1-bea1-287490819046.png">

calloc() : 由系统分配实际的内存空间，完整流程图：

<img width="947" alt="image" src="https://user-images.githubusercontent.com/18325280/188321511-2617bf35-124e-4146-92e0-253d30d91610.png">

栈(stack [stæk])的空间由操作系统进行分配，分配发生在连续的内存块上，向低内存地址堆扩展的

堆(heap[hiːp])的空间需要手动分配，堆是向高地址扩展的数据结构。

init 方法又做了什么 ？

init 方法直接返回self，并没有做任何处理。

那问题来了，既然什么都没做为什么要有这个方法呢 ？

原因：在开发过程中会有很多不同的需求，经常性的需要通过重写来解决，而init方法就是系统提供给开发者重写的方法，init方法调用也是官方推荐标准写法

<img width="641" alt="image" src="https://user-images.githubusercontent.com/18325280/188321562-ee6b50fc-1d79-452f-b064-807779d22a54.png">

+ (instancetype)new 方法

<img width="687" alt="image" src="https://user-images.githubusercontent.com/18325280/188321550-aeac34bb-d47a-4110-b986-2ccb0e60fdf4.png">

new方法本质上是一个对象初始化器，底层直接调用 callAlloc获得初始化成功的对象再执行init方法, 可以直接认为new方法就是[[类 alloc]init] 的简写

是否所有的OC对象初始化都需要调用init方法 ？

不是，应该说是继承自NSObject基类的OC对象，初始化时需要按照标准写法调用init方法；NSProxy同样是OC对象，同时也是基类；且没有init方法；

疑问：使用new来初始化一个对象和使用alloc init 有没有什么不同；会不会有什么潜在的安全性问题 ？

会有问题,一般情况下这么写看起来没有任何问题，可以开辟内存空间并且看起来还少调用了一个方法；但是有问题就在于，编写程序时情况是多样的；当一个同学编写的类自定义了一个方法：initWithCache，且使用这个类必须要调用initWithCache方法而不是init方法时；这种写法就行不通了，因为new内部只会调用系统的init方法的

可能有的同学会说那写init 方法也不行啊，是不行但是如果留心的话就会发现写init方法时编译器会提示initWithCache的；这样写的是比较安全的方式；因为你的同事不一定会事事都能够同步给你，他可能也很忙。或者忘记了；所以尽可能的使用alloc init 这种标椎写法；在协作中 ！ 





