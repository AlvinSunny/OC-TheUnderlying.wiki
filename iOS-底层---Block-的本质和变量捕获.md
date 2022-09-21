>本文源自本人的学习记录整理与理解，其中参考阅读了部分优秀的博客和书籍，尽量以通俗简单的语句转述。引用到的地方如有遗漏或未能一一列举原文出处还望见谅与指出，另文章内容如有不妥之处还望指教，万分感谢 ！

## 什么是block ?

block是封装一段代码实现（也可以理解为一种闭包），在合适的时机进行调用；

## block 的本质是什么 ?
block 本质上是一个OC 对象，它的内部有个isa指针；
block 是封装了函数调用以及函数调用环境的OC对象；

## block的继承关系是什么❓

```
void (^block1)(void) = ^{
    NSLog(@"block1");
};
NSLog(@"%@",[block1 class]);
NSLog(@"%@",[[block1 class] superclass]);
NSLog(@"%@",[[[block1 class] superclass] superclass]);
NSLog(@"%@",[[[[block1 class] superclass] superclass] superclass]);
NSLog(@"%@",[[[[[block1 class] superclass] superclass] superclass] superclass]);
```

输出结果：
NSGlobalBlock
__NSGlobalBlock
NSBlock
NSObject
null

```
运行时 -->  __NSGlobalBlock__ ( 编译时 -->   _NSConcreteGlobalBlock ) 
运行时 -->  __NSMallocBlock__ ( 编译时 -->   _NSConcreteMallocBlock )
运行时 -->  __NSStackBlock__  ( 编译时 -->   _NSConcreteStackBlock )
```

结论：运行时block的真实类型是：NSGlobalBlock、NSStackBlock、NSMallocBlock; 都继承自NSBlock，而`NSBlock`继承自`NSObject`

>底层结构图

![QQ20200305-202522@2x.png](https://upload-images.jianshu.io/upload_images/4068785-52704f9308d7e1b4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


##Block 的用途

>1. 作为类的属性。

声明格式：@property (nonatomic, copy) 返回值  (^block名称)(参数)
```
#import "DetailViewController.h"

@interface DetailViewController ()
@property (nonatomic, copy) void (^detaiBlock)(NSInteger);
@end

@implementation DetailViewController

- (IBAction)test2:(id)sender {
    NSInteger index = 1;
    if (self.detaiBlock) {
        self.detaiBlock(index);
    }
}

```
>2. 写在方法里作为局部变量

声明格式：返回值 (^block名称)(参数) =  ^ 返回值(参数)

```
 - (IBAction)test1:(id)sender {
    
    void (^testBlock)(NSString *) = ^void(NSString *name) {
        //self.nameLabel.text = name;
        NSLog(@"name:%@",name);
    };
    
    testBlock(@"1");
}
```

>3. 自定义作为方法参数。

声明格式：typedef 返回格式(^block名字)(参数)

示例

```
typedef void(^AlTextViewHandler)(AlTextView *textView);

/*! @brief 设定文本改变Block回调. (切记弱化引用, 以免造成内存泄露.)
 */
- (void)addTextDidChangeHandler:(AlTextViewHandler)eventHandler;

- (void)addTextDidChangeHandler:(AlTextViewHandler)changeHandler{
    _changeHandler = [changeHandler copy];
}

```

### Block 底层

block 本质上就是一个OC对象，而OC对象底层是一个结构体；所以block实际上就是一个结构体。




### 无参数block 示例代码：

```
int main(int argc, const char * argv[]) {
    @autoreleasepool {

         void (^block)(void) = ^{
            NSLog(@"Hello, World!");
        };

        block();

    }
    return 0;
}
```

通过clang 编译器编译后

```
block底层结构
struct __block_impl {
  void *isa;
  int Flags;
  int Reserved;
  void *FuncPtr; //指向将来需要执行的函数的地址
};

struct __main_block_impl_0 {

  struct __block_impl impl;    //impl 是一个结构体 其中有isa指针，说明block是oc对象
  struct __main_block_desc_0* Desc ；//block描述信息
 // 构造函数（类似于OC的init方法），返回结构体对象
  __main_block_impl_0(void *fp, struct __main_block_desc_0 *desc, int _age, int flags=0) : age(_age) {
    impl.isa = &_NSConcreteStackBlock;
    impl.Flags = flags;
    impl.FuncPtr = fp;
    Desc = desc;
  }
};

编译后 main 函数

// 封装了block执行逻辑的函数
static void __main_block_func_0(struct __main_block_impl_0 *__cself) {

            NSLog((NSString *)&__NSConstantStringImpl__var_folders_2r__m13fp2x2n9dvlr8d68yry500000gn_T_main_c60393_mi_0);
        }

static struct __main_block_desc_0 {
  size_t reserved;
  size_t Block_size; // 存储的是block所占用内存空间的大小
} __main_block_desc_0_DATA = {
 0,
 //sizeof() 函数的作用是用来获取一个对象占用内存空间大小
 sizeof(struct __main_block_impl_0) 
};

int main(int argc, const char * argv[]) {
    /* @autoreleasepool */ { __AtAutoreleasePool __autoreleasepool; 

      //定义block变量
      void (*block)(void) = (void (*)())&__main_block_impl_0(
                                                   (void *)__main_block_func_0,
                                                   &__main_block_desc_0_DATA
                                                   );

   //调用执行block内部代码。
        ((void (*)(__block_impl *)((__block_impl *)block)->FuncPtr)((__block_impl *)block, 10, 10);


/** 简化掉强制转换之后的代码*/

      //定义block变量
        void (*block)(void) = &__main_block_impl_0(
                                                   __main_block_func_0,
                                                   &__main_block_desc_0_DATA
                                                   );

   //调用执行block内部代码。
        block->FuncPtr(block);

    }
    return 0;
}

```

>关系图表示

![QQ20200306-211850@2x.png](https://upload-images.jianshu.io/upload_images/4068785-1e213ba4756f9ec4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 有参数 block 示例代码：

变量捕获 (capture)

![QQ20200306-153205@2x.png](https://upload-images.jianshu.io/upload_images/4068785-110b7ff016818b97.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

局部变量：

auto 变量        -->  值传递，每定义一个局部变量默认就是auto变量（自动变量）

static 变量      -->  指针传递  （静态变量）

register 变量  -->  建议存储时尽量使用寄存器来存储被修饰的值，很少使用可以不考虑。且和auto变量一样是值传递的


```
        //auto：自动变量，离开作用域就销毁
        auto int age = 10;
        static int height = 10;

        void (^block)(void) = ^{
            // age的值捕获进来（capture）
            NSLog(@"age is %d, height is %d", age, height);
        };

        age = 20;
        height = 20;

        block();
        
      
```

NSLog输出结果

![QQ20200306-154654@2x.png](https://upload-images.jianshu.io/upload_images/4068785-1e8b7e6f823e107a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

编译后的执行逻辑

```

struct __test_block_impl_0 {
  struct __block_impl impl;
  struct __test_block_desc_0* Desc;
 //重点在下面代码 
  int age;
  int *height; 
  __test_block_impl_0(void *fp, struct __test_block_desc_0 *desc, int _age, int *_height, int flags=0) : age(_age), height(_height) {
    impl.isa = &_NSConcreteStackBlock;
    impl.Flags = flags;
    impl.FuncPtr = fp;
    Desc = desc;
  }
};

最终执行的代码
static void __test_block_func_0(struct __test_block_impl_0 *__cself) {
  int age = __cself->age; // bound by copy
  int *height = __cself->height; // bound by copy
        NSLog((NSString *)&__NSConstantStringImpl__var_folders_2r__m13fp2x2n9dvlr8d68yry500000gn_T_main_d2875b_mi_0, age, (*height));
    }

```

>register 变量

![QQ20200306-155452@2x.png](https://upload-images.jianshu.io/upload_images/4068785-776693fee3940d82.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

>疑问：为什么auto变量是值传递，而static变量是指针传递呢 ？

这个是和作用域有关, auto变量的作用域是在本方法内才有效且随时可能销毁，当方法执行结束后就销毁掉了；static 修饰的局部变量的作用域虽然也是在本方法中有效，但是不会随着方法执行结束被销毁；static关键字可延长局部变量的生命周期，直到程序结束才销毁；只会初始化一次且在程序中只有一份内存。


>考题：下面的self会被捕获吗 ？

```
- (void)test
{
    void (^block)(void) = ^{
        NSLog(@"-------%d", self);
    };
    block();
}

```

分析：XXX  *self  和 SEL  cmd 实际上是调用方法时传递的参数，而参数肯定是局部变量所以肯定会被捕获的。

```
struct __XXX__test_block_impl_0 {
  struct __block_impl impl;
  struct __MJPerson__test_block_desc_0* Desc;
  XXX *self; 
  __XXX__test_block_impl_0(void *fp, struct __XXX__test_block_desc_0 *desc, XXX *_self, int flags=0) : self(_self) {
    impl.isa = &_NSConcreteStackBlock;
    impl.Flags = flags;
    impl.FuncPtr = fp;
    Desc = desc;
  }
};

```

全局变量

全局变量不需要捕获，因为它的访问范围是在本文件的任何地方都可以访问，所以不需要捕获就能够访问。


> 下面test方法中存在捕获吗 ？如果存在，捕获方式是什么 ？捕获的对象是哪个 ？为什么 ？

```
- (void)test
{
    void (^block)(void) = ^{
        NSLog(@"-------%d", _name);
    };
    block();
}

```

答：存在捕获；捕获的方式指针捕获；捕获的是self也就是当前类。

原因：_name 是成员变量，成员变量的访问是通过self; 本质上_name 的访问是 self ->name ;就是说需要先拿到self当前对象，通过self找到name进行访问。

> 接着上面的把_name 改为 self.name ,同样的问题结果一样吗 ？

答：和_name 相同，因为只要用到了self 就一定会捕获的。再换成是[self name]也是一样。


>如何判断block 会不会捕获外部变量 ？

答 ：判断该变量是不是局部变量，如果是就肯定会被捕获；只是有值捕获和指针捕获的区别；全局变量是不会被捕获的 ！


