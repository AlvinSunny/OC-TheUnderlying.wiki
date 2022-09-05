> 首先来了解一下类的结构

<img width="666" alt="image" src="https://user-images.githubusercontent.com/18325280/188356802-40a00c85-1eae-45d4-aae7-3cd4761f980f.png">

> 什么是Category ? 使用场景呢 ？有什么特点 ？

category是Objective-C 2.0之后添加的语言特性，同行口中的分类、类别其实都是指的category，category的主要作用是为已经存在的类添加方法。这是category的主要使用场景。

apple推荐的category使用场景：

1. 需求变更，为已经存在的类添加方法。

2. 一个类是由多人协作开发（例如使用git），每个人都可以写一个新的类别

3. 装饰一个基础类。例如觉得NSString不够用，可以新建个类别来补充

其他的使用场景

\bullet 模拟多继承（另外可以模拟多继承的还有protocol）

\bullet 把framework的私有方法公开

优点：

\bullet 可以减少单个文件的体积

\bullet 可以把不同的功能组织到不同的category里

\bullet 可以由多个开发者共同完成一个类

\bullet 可以按需加载想要的category

\bullet 声明私有方法

apple 的SDK中就大面积的使用了category这一特性。比如UIKit中的UIView。apple把不同的功能API进行了分类，这些分类包括UIViewGeometry、UIViewHierarchy、UIViewRendering等。

category特点

\bullet category只能给某个已有的类扩充方法，不能扩充成员变量。（成员变量不是属性这点要注意）

\bullet category中也可以添加属性，只不过@property只会生成setter和getter的声明，不会生成setter和getter的实现以及成员变量。

\bullet 如果category中的方法和类中原有方法同名，运行时会优先调用category中的方法。也就是，开发中尽量保证不要让分类中的方法和原有类中的方法名相同。避免出现这种情况的解决方案是给分类的方法名统一添加前缀。比如category_。

\bullet 如果多个category中存在同名的方法，运行时到底调用哪个方法由编译器决定，最后一个参与编译的方法会被调用。


> Cateogry-底层结构

首先了解Cateogry的加载处理过程，总体可分为两个步骤：编译时载入内存、runtime框架合并方法到类对象或元类对象的列表中 , 这两步都是在进入`main函数之前`完成的

编译时：编译器会把所有的分类编译成以下的结构体，里面存储着分类的对象方法、类方法、属性、协议信息

<img width="628" alt="image" src="https://user-images.githubusercontent.com/18325280/188356946-111d0659-4708-4191-beea-a1500b8e61a2.png">

完成类注册和修正之后(map_images_nolock)，runtime读取镜像加载可执行文件(_read_images)时会将所有分类的数据合并到相关的类信息中（类对象、元类对象中）

<img width="671" alt="image" src="https://user-images.githubusercontent.com/18325280/188356985-dc1d43d5-eca8-485b-9b6c-166cdb6df5e0.png">

1. _objc_init  : 初始化runtime，进行了一些初始化操作，注册了镜像状态改变时的回调函数

2. map_images() :  主要是加锁并调用 map_images_nolock

3. map_images_nolock : 完成所有 class 的注册、fixup等工作，还有初始化自动释放池、初始化 side table 等工作并在函数后端调用了 _read_images

4. _read_images ： 读取镜像，加载可执行文件，比如加载类、Protocol、Category

5. remethodizeClass :  针对类对象中的对象方法列表和元类对象中的类方法列表中的方法重新组织。

内部调用

1 >. attachCategories(类对象/元类对象，分类结构体列表，bool flush_caches(是否刷新缓存))；-->>> 简单来说就是将某个类的所有分类的方法、属性、协议合并到方法、属性、协议数组中。

2 >. attachLists: 首先根据传入参数计算所需占用的内存大小，进行扩容，然后 将所有分类的对象方法、属性、协议方法，附加到类对象的列表中，如果是类方法则附加到元类对应的列表中。

<img width="713" alt="image" src="https://user-images.githubusercontent.com/18325280/188357022-af3188a2-6a18-4055-887d-a9464ccaab2d.png">

3>. realloc 、 memmove 、memcpy: 重新分配内存，进行内存挪动，内存拷贝，最终完成合并操作

<img width="647" alt="image" src="https://user-images.githubusercontent.com/18325280/188357050-049364e1-9471-495f-9187-e3c978e6794d.png">

> Cateogry-memmove、memcpy区别

memmove ：内存挪动   memcpy ：内存拷贝

1. memmove 一般应用在同一块内存中的元素移动，在这个应用场景下使用； 此时用memcpy就是对其他数据的覆盖 要考虑清楚这是否是我们想要的结果

2. memcpy 可以应用在同一块内存也可应用在两块不同内存 ，一般应用在把其他地方的数据添加到新的内存空间中

3. memmove内部会判断是向左还是向右挪动数据，而memcpy不会管这个。

> Cateogry-load-基本使用 

<img width="626" alt="image" src="https://user-images.githubusercontent.com/18325280/188357096-0663e036-20b1-4892-bf94-5f87dff8859d.png">

注： 类的load方法调用顺序的影响因素是继承，分类的load方法调用顺序的影响因素是编译顺序 跟继承无关

> Cateogry-initialize-基本使用

<img width="674" alt="image" src="https://user-images.githubusercontent.com/18325280/188357180-73b26a3a-b3b7-4be6-8d3a-a04636efec53.png">

> 子类没有实现+initialize方法，会调用父类的+initialize方法，就是说父类的这个方法会被多次调用，那么是不是说父类被初始化多次呢？

答 ：并不是这样的，子类没有实现+initialize，会调用父类的相同方法，但是返回是是子类对象。父类实际上只在第一次进行初始化本身。

> Cateogry-load、initialize总结

<img width="651" alt="image" src="https://user-images.githubusercontent.com/18325280/188357348-6ac47619-3928-4648-8ee7-ac1a2c447bc9.png">

相关问题：

分类的方法实现是在那个阶段被合并到类的方法列表中的 ？

加载完类的原有方法后再通过runtime的attachCategories函数合并到方法列表

分类中实现了类中原有的方法，调用时会执行那个 ？如果有多个分类都实现了这个方法 又会调用那个 ？

\bullet 方法的调用底层消息发送机制来完成，消息发送机制的基本原理就是拿到实例对象的isa进行方法查找，一旦找到就直接调用。上述问题出现多个分类和类都实现了同样的方法，那么就看谁先被找到就执行谁的方法。

\bullet 分类和类都实现了同一个方法，会调用分类的方法实现。多个分类都实现了相同的方法，会调用最后被编译的分类的方法实现。因为类和其分类的方法添加规则是这样的(以对象方法为例）：

1. 先把类的对象方法添加到类对象的methods二维列表中；

2. runtime api 会获取分类的方法列表，把方法列表添加到类对象methods列表的最前位置；原来的方法列表依次向后移动。如果有多个分类那么最后编译的分类的方法列表最终会被放在methods列表的最前面；就是后进先出（最后编译进来的分类，最先被调用）！

> 那么编译顺序可以手动控制吗？
可以的 !  TARGETS -- > Build Phases --> Compile Sources  

<img width="689" alt="image" src="https://user-images.githubusercontent.com/18325280/188357397-9d486712-4d42-42ab-ad15-fbdfc1fd7e7a.png">

需要注意的有两点：

1)、category的方法没有“完全替换掉”原来类已经有的方法，也就是说如果category和原来类都有methodA，那么category附加完成之后，类的方法列表里会有两个methodA。

2)、category的方法被放到了新方法列表的前面，而原来类的方法被放到了新方法列表的后面，这也就是我们平常所说的category的方法会“覆盖”掉原来类的同名方法，这是因为运行时在查找方法的时候是顺着方法列表的顺序查找的，它只要一找到对应名字的方法，就会罢休，殊不知后面可能还有一样名字的方法

> 分类重写了原有类的方法`test`，但是我想在方法调用时依然执行原有类的`test`方法该如何实现 ？

通过runtime API `Method *class_copyMethodList(Class cls, unsigned int *outCount)`来获取方法列表，倒叙拿到原有类的实现进行调用；但需要注意这种方法是需要调用`free()`自己手动释放内存的



