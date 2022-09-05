isa和superclass 逻辑图

<img width="576" alt="image" src="https://user-images.githubusercontent.com/18325280/188345206-8b6dbf8f-460a-4531-a016-b1382efe4a8e.png">

instance of Subclass  ：子类的实例对象

Subclass（class）：子类的类对象

Subclass （meta）：子类的元类对象

instance of Superclass : 父类的实例对象

Supercalss (class)  :  父类的类对象

Superclass  (meta) :  父类的元类对象

instance of Root class  :  根类的实例对象（基类的实例对象）

Root class（ class ）   ：根类的类对象

Root class (meta)         :    根类的元类对象

根类、基类 一般都是指：NSObject 

ISA指针指向：

  <1> instance（实例）对象的isa指向其class对象；

  <2> class对象的isa指针指向meta-class（元类）对象

  <3> meta-class（元类）对象的isa指针指向基类(一般是指NSObject)的meta-class对象

但是被KVO监听的对象除外，因为KVO监听会在运行时生成新的衍生类isa指针指向的是这个衍生类

superclass 指针指向：

<1> class对象的superclass指向父类的class对象（如果这个class对象没有父类，那么它的superclass指针为空）

<2> meta-class对象的superclass指向父类的meta-class对象,  根类的meta-class对象的superclass指向根类自己的class对象



instance 调用对象方法的轨迹

先通过 isa 指针找到 实例对象的类对象，查看类对象缓存中是否存在这个方法，存在就直接展开调用，没有就从方法列表中查找 找到直接调用并假如到缓存列表中，如果不存在，需要通过类对象的superclass指针找到类对象的父类，查看父类中是否存在这个方法，存在就直接展开调用并把方法实现假如到缓存；不存在就找父类的父类，直到找到NSObject，存在这个方法就展开调用并把方法实现假如到缓存 ，不存在就抛出方法未找到的异常错误。（reason : " [JDLLPerson test] : unrecognized selector sent to class 0x100011a0 " ）

class 调用类方法的轨迹

先通过isa指针找到类对象的元类对象，查看缓存是否存在这个方法，存在就直接展开调用， 没有就从方法列表中查找 找到直接调用并假如到缓存列表中， 如果不存在，需要通过元类对象的superclass指针找到父类的元类，查看父类的元类中是否存在这个方法，存在就直接展开调用并把方法实现假如到缓存；不存在就找父类的元类的父类的元类，直到找到NSObjcet的元类，存在这个方法就展开调用并把方法实现假如到缓存，不存在就去找NSObjcet的类对象，存在这个方法就展开调用 并把方法实现假如到缓存，不存在就抛出方法未找到的异常错误。reason : " [JDLLPerson test] : unrecognized selector sent to class 0x100011a0 " ）

为什么会设计出实例对象、类对象、元类对象呢 ？直接存储所有信息不好吗 ？

元类：在[面向对象程序设计](https://links.jianshu.com/go?to=https%3A%2F%2Fbaike.so.com%2Fdoc%2F6507781-6721503.html)中，元[类](https://links.jianshu.com/go?to=https%3A%2F%2Fbaike.so.com%2Fdoc%2F2178670-2305407.html)（英语：metaclass）是一种实例是类的类。普通的类定义的是特定对象的行为，元类定义的则是特定的类及其对象的行为。

类：类（英语：class）在面向对象编程中是一种面向对象计算机编程语言的构造，是创建对象的蓝图，描述了所创建的对象共同的[属性](https://links.jianshu.com/go?to=https%3A%2F%2Fzh.wikipedia.org%2Fw%2Findex.php%3Ftitle%3D%25E5%25B1%259E%25E6%2580%25A7_%28%25E8%25AE%25A1%25E7%25AE%2597%25E6%259C%25BA%25E7%25A7%2591%25E5%25AD%25A6%29%26action%3Dedit%26redlink%3D1)和方法。 引自[维基百科 类](https://links.jianshu.com/go?to=https%3A%2F%2Fzh.wikipedia.org%2Fwiki%2F%25E7%25B1%25BB_%28%25E8%25AE%25A1%25E7%25AE%2597%25E6%259C%25BA%25E7%25A7%2591%25E5%25AD%25A6%29)

个人猜测：这是一套内存优化方案；假设如果一个对象需要被创建10万次，如果把所有的信息都存储在实例对象里，申请内存、内存对齐、释放内存都会大大的消耗有限的资源；反之把成员变量值放在实例对象，把对象方法、协议方法、属性信息放在类对象内存，把类方法放在元类内存中；这样的划分更加清晰；因为方法、属性信息这些一般频繁修改的情况很少了，编译阶段类结构初始化时就可以搞定，运行时是需要操作实例对象会轻很多；

总结：

 - 把对象方法、类方法拆分到不同类中存储，可以保证实例对象申请内存空间最小，速度也最快；运行时高频次的创建销毁对象的情况是常见的，如果把所有信息都放在一起，每次内存对齐计算、内存申请、开辟空间会是一个很大的性能消耗，个人理解是出于这样的原因才设计了这么一套内存优化设计！

- 由于底层方法调用的时候是不带`加号`和`减号`的，所以需要在设计上先区分出来，方法调用的时候直接调用即可

子类有一个类方法声明 没有实现 父类有一个同名的对象方法声明和实现，子类调用类方法会发生什么 ？追问：反过来子类有对象方法声明没有实现，父类有类方法声明和实现 ，子类调用对象方法会发生什么 ？

前提是：没有实现相关的`动态添加实现`且没有`方法签名`且没有`转发给其他类`逻辑

问题一  子类只有类方法声明没有对应的实现，父类有同名的对象方法和实现；这个需要分开讨论：系统方法和自定义方法

- 同名系统方法，部分方法可以调用成功 比如copy、mutableCopy, 但调用后没有崩溃不代表就起作用了 , 因为有些系统方法是没有实际实现的，本身就是提供给开发者重写的 比如forwardingTargetForSelector方法; 同时也有调用失败的就比如：dealloc、doesNotRecognizeSelector这样的特殊方法

- 自定义方法，如果给基类添加了分类并且实现了同名对象方法，此时可以调用成功 

- 其他情况(比如: 声明实现同名对象方法的父类不是基类)都会崩溃 报方法找不到的错误

其底层原理是基类元类对象的父类比较特殊是基类的类对象，类对象中就存储了对象方法

问题二  崩溃