首先看一段代码：
<img width="693" alt="image" src="https://user-images.githubusercontent.com/18325280/188321972-bdb4b7a7-3565-4ce7-a255-af687b47f48f.png">

什么是size_t ?

size_t 类型定义在cstddef头文件中，该文件是C标准库的头文件stddef.h的C++版。

 它是一个与机器相关的unsigned（无符号）类型，其大小足以保证存储内存中对象的大小。

例如：我们常用的sizeof()操作的返回值就是 size_t类型的

 例如：在用下标访问元素时，vector使用vector::size_type作为下标类型，而数组下标的正确类型则是size_t。

 vector使用的下标实际也是size_t，源码是typedef size_t size_type。

 因为size_t类型的数据其实是保存了一个整数，所以它也可以做加减乘除，也可以转化为int并赋值给int类型的变量。

 为什么要有size_t类型？

 在C++中，设计 size_t 就是为了适应多个平台的 。size_t的引入增强了程序在不同平台上的可移植性。size_t是针对系统定制的一种数据类型，一般是整型，因为C/C++标准只定义最低的位数，而不是必需的固定位数。而且在内存里，不论对数字的 高位对齐存储 或 低位对齐存储各系统都不一样。为了提高代码的可移植性，就有必要定义这样的数据类型。一般这种类型都会定义到它具体占几位内存等。

 例如：在32位系统中size_t是4字节的，而在64位系统中，size_t是8字节的，这样利用该类型可以增强程序的可移植性。
分析可以得出一个结论：

系统分配了16个字节给NSObject对象（通过malloc_size()函数获得），但是NSObject内部只使用了8个字节的空间（64bit环境下，可以通过class_getInstanceSize()函数获得；同时也可以通过 sizeof()运算符来获得）。

在内存中的表现是：

<img width="463" alt="image" src="https://user-images.githubusercontent.com/18325280/188321998-5f098a39-65aa-483a-a91f-bb3cffca1393.png">

查看ios开源的[底层源码](https://links.jianshu.com/go?to=https%3A%2F%2Fopensource.apple.com%2Ftarballs%2F)，了解class_getInstanceSize()、malloc_size()的执行逻辑

<img width="641" alt="image" src="https://user-images.githubusercontent.com/18325280/188322008-7a0a7151-fedc-4b6e-8bbc-32f5d011d319.png">

class_getInstanceSize()执行流程图：
<img width="601" alt="image" src="https://user-images.githubusercontent.com/18325280/188322021-dfcbb913-9a13-4fbc-9534-4770c54af059.png">

通过lldb命令来输出一个对象的内存表现情况：
<img width="471" alt="image" src="https://user-images.githubusercontent.com/18325280/188322031-40d8c1c9-351f-4443-b158-b0cf90f6f946.png">
从指令 memory read 0x10331a920 输出的结果可以看出(0x10331a920 ：41 91 6c a9 ff ff 1d 00 00 00 00 00 00 00 00 )从41--00共16个字节其中[41 91 6c a9 ff ff 1d ]是有值得说明已经有数据存在。

列举常见的[lldb指令](https://www.jianshu.com/p/6b6687b7a639)
print 、p : 打印对象（以16进制8字节的方式输出）

po : 打印对象

memory read/数量格式字节数 内存地址 ：输出内存16进制 16字节（读取内存）

x/数量格式字节数 内存地址：输出内存16进制  格式化排列（读取内存）

memory write 内存地址 数值，如memory write 0x0000010 10 : 修改内存中的值

<img width="489" alt="image" src="https://user-images.githubusercontent.com/18325280/188322102-142b269b-52e3-46ea-beba-080fab2bf2ce.png">


