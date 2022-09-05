思考：为什么要把OC代码转换为C、C++代码呢 ？

作为一名iOS开发者肯定都很想知道，自己编写的代码的底层实现是怎样的；了解底层实现有助于在开发中更容易的来解决一些异常的问题，而且有助于面试题的解答；目前很多公司面试都会问一些底层实现原理来考验开发者能力的深度。

如何把OC转化为C、C++？

想解决这个问题呢，会用到编译器；那么编译器是什么 ？

简单来说编译器是把我们的高级编程语言通过一系列的操作转化成可被计算机执行的机器语言。那么编译器的设计可分为三段分别为：前端(Frontend) 、优化器(Optimizer)、后端(Backend)

<img width="638" alt="image" src="https://user-images.githubusercontent.com/18325280/188321350-1f04e4bb-eb72-4a44-9c5f-88ffd990a486.png">

1. 其中前端负责分析源代码，可以检查语法错误，并构建针对语言的抽象语法树（AST）
2. 抽象语法树可以进一步转换优化，最终转化为新的表示方式，然后再交给让优化器和后端处理
3. 最终由后端生成可执行的机器码

编译过程又可分为

1.源代码（source code）->

2.预处理器（preprocessor）->

3.编译器（compiler）->

4.汇编程序（assembler）->

5.目标代码（object code）->

6.链接器（Linker）->

7.可执行文件（executables）

而在这个过程中有两个很重要的就是Clang（前端）+  LLVM （后端）这个编译器的作者是大名鼎鼎的Swift之父Chris Lattner(克里斯·拉特纳)。另值得注意的是这只是适应于Objective-C语言的编译器；并不适用于Swift语言，Swift的编译器是[Swift编译器](https://www.jianshu.com/p/7c894f9b7b02)。

而这里需要用到xcode自带的一个编译器前端 -- > Clang  ,操作方法很简单：

1.  需要有一个工程项目，使用命令行工具 cd 来到工程文件

2.  选择一个想要转换的文件比如main.m 文件，输入命令  xcrun -sdk iphoneos   clang -arch arm64 -rewrite-objc main.m -o main-arm64.cpp

 (注解：xcrun :Xcode 工具，-sdk: 平台 iphoneos就是iOS平台， -arch: 基于什么架构 苹果手机是基于arm64的，-rewrite-objc :重写oc文件，-o：输出到那个文件，文件名自定义)



3. 如果被转换的代码中的对象有用到__weak修饰，这时上面的命令是不行的会报：

cannot create __weak reference in file using manual reference 

解决方案：支持ARC、指定运行时系统版本比如 

xcrun -sdk iphoneos clang -arch arm64 -rewrite-objc -fobjc-arc -fobjc-runtime=ios-8.0.0 main.m