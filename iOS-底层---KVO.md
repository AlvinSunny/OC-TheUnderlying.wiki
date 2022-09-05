KVO的全称是Key Value  Observing, 俗称“键值监听”，可以用于监听某个对象属性值得改变。

> 最常见的使用方法

<img width="673" alt="image" src="https://user-images.githubusercontent.com/18325280/188354828-5b558986-5308-4c66-b4b5-fde244d3db4a.png">

> KVO 衍生类图解：

<img width="684" alt="image" src="https://user-images.githubusercontent.com/18325280/188354858-22c5d9b8-29c5-4890-b1c0-31bd4ce07708.png">

注：

NSKVONotifying_XXX ：KVO监听时系统自动生成的类

NSKVONotifying_XXX类对象中存储了 ：

`isa`指针  : 指向元类对象，而这个元类对象的ISA指向 NSObject 的根元类

`superclass` 指针：指向原来的实例对象的类对象，也就是说指向在添加KVO监听之前的类对象；而这个类对象在该实例对象添加KVO监听后成为了衍生类的父类。

`setAge`: 衍生类重写了属性setter方法，用来赋值；但实际赋值操作仍在原有类中实现

`class` : 衍生类重写class方法是为了不希望开发者了解到系统API的内部实现。直接返回原有类的类对象

`dealloc`:  衍生类重写dealloc方法便于管理监听的移除

`_isKVOA`: 此方法是为了给开发者一个可以判定对象是否添加KVO监听服务


疑问：为什么不重写getter方法？

因为getter中的实现是直接返回成员变量，而且通常是系统自动实现；子类不需要再重写，父类中有了就可以。

<img width="670" alt="image" src="https://user-images.githubusercontent.com/18325280/188354950-7a8b5585-35c9-49f3-86c3-494e34b55363.png">

> KVO属性监听的内部调用逻辑--伪代码实现如下

<img width="658" alt="image" src="https://user-images.githubusercontent.com/18325280/188354992-86b19319-91a2-447a-8bd8-eabe7d774456.png">

