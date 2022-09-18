
<img width="373" alt="image" src="https://user-images.githubusercontent.com/18325280/190916861-8440cda3-941b-4b4d-8939-74b7f1aff3b4.png">

首先我们先来看一下[苹果文档](https://developer.apple.com/documentation/objectivec/objective-c_runtime/null_values)上的解释：

- `nil`：Defines the id of a null instance.（定义空实例的id）
- `Nil`：Defines the id of a null class.（定义空类的id）
- `NULL`: C语言中的空指针
- `null`：Returns the singleton instance of NSNull.（返回NSNull的单例实例）
- `NSNull`：A singleton object used to represent null values in collection objects that don’t allow nil values.（用于表示不允许空值的集合对象中的空值的单例对象）

先通过打印看下它们的值

```
   NSLog(@"%@",nil);  //(null)
   NSLog(@"%@",Nil);  //(null)
   NSLog(@"%@",NULL); //(null)
   NSLog(@"%@",[NSNull null]); //<null>
   我们可以看到，前三个的打印值是一样的，而NSNull的打印值不太一样
```

#### nil

定义

```
#ifndef nil  
# if __has_feature(cxx_nullptr)  
#   define nil nullptr  
# else  
#   define nil __DARWIN_NULL  //OC
# endif  
#endif  
```

其中__has_feature(cxx_nullptr)用于判断C++中是否有nullptr特性，对于普通iOS开发者来说，nil的定义形式为：

```#   define nil __DARWIN_NULL ```

就是说nil最终是__DARWIN_NULL的宏定义， __DARWIN_NULL是定义在_types.h中的宏，其定义形式如下

```
#ifdef __cplusplus  
#ifdef __GNUG__  
#define __DARWIN_NULL __null  
#else /* ! __GNUG__ */  
#ifdef __LP64__  
#define __DARWIN_NULL (0L)  
#else /* !__LP64__ */  
#define __DARWIN_NULL 0  
#endif /* __LP64__ */  
#endif /* __GNUG__ */  
#else /* ! __cplusplus */  
#define __DARWIN_NULL ((void *)0) //最终定义
#endif /* __cplusplus */  

```

非C++代码的 __DARWIN_NULL最终定义形式如下：

```#define __DARWIN_NULL ((void *)0) ```

所以 `*nil`本质上是 `(void)0`

用处: 用于标识指向Objective-C中对象的指针为空

```
NSString *string = nil;  
id anyObject = nil;  
```

#### Nil

定义

```
#ifndef Nil  
# if __has_feature(cxx_nullptr)  
#   define Nil nullptr  
# else  
#   define Nil __DARWIN_NULL  
# endif  
#endif  

```

nil和Nil一样, `*Nil`本质上也是 `(void)0`

用处:  用于表示OC类(Class)类型的变量值为空

``` Class anyClass = Nil;   ```

#### NULL

定义

```
#undef NULL  
#ifdef __cplusplus  //定义这个符号就表示是C++环境
#  if !defined(__MINGW32__) && !defined(_MSC_VER)  
#    define NULL __null  
#  else  
#    define NULL 0  
#  endif  
#else  
#  define NULL ((void*)0)  //在C语言中NULL是强制类型转换为void *的0
#endif 
```

在C语言中NULL是个指针变量,指向地址0; int *p; 你可以 p = (int *)0; 但是不可以 p = 0,因为类型不同p是一个指针变量

其中__cplusplus表示C++环境，所以对于普通的iOS开发者来说，通常NULL的定义就是：

```#  define NULL ((void*)0)  ```

NULL本质上是:  (void)) * NULL 是C语言空指针

NULL有什么作用？

- C语言的精髓就是指针,指针是可以指向内存地址的,程序员可以直接读写内存好处是效率高,坏处是如果访问的内存是不该访问的内存地址,就会造成段错误或者非法修改数据导致程序运行异常;所以C语言中,对指针变量的引用要谨慎

- 当我们定义一个局部指针变量时,因为临时变量都是从栈申请的,变量的初始值是随机的,导致刚申请的指针变量指向的内存地址是不可预知的;如果我们定义了一个变量而没有去初始化,直接解引用就会导致段错误或修改了不该访问的内存地址的数据,导致段错误已经是非常好的情况了会生成core文件,比较容易发现;最怕的是程序没有报错,而是指针刚好指向了一个可以访问的内存地址,通过这个指针变量把一些不该修改的数据给改掉了

- NULL的作用就是当一个指针变量没有被显性初始化时,将该指针变量的值赋为NULL; 解引用前判断指针变量是否为NULL,如果为NULL说明该指针没有初始化过,不可解引用需要先初始化

```
char *string = NULL;  
```

####  NSNull

```
@interface NSNull : NSObject <NSCopying, NSSecureCoding>  
  
+ (NSNull *)null;  
  
@end  
```

用处:  从定义中可以看出，NSNull是一个Objective-C类，只不过这个类相当特殊，因为它表示的是空值，即什么都不存。它也只有一个单例方法+[NSNUll null]。该类通常用于在集合对象(数组、字典、集合)中保存一个空的占位对象。

我们通常在定义NSArray数组时：

```
NSArray *arr = [NSArray arrayWithObjects:@"wang",@"zhang",nil]; 
```

在NSArray中只要遇到了nil，NSArray就会认为数组元素该截止了，即NSArray只关注nil之前的对象，nil之后的对象会被抛弃。比如下面的写法：

```
NSArray *arr = [NSArray arrayWithObjects:@"wang",@"zhang",nil,@"zhi"]; 
```

此时，NSArray就只会保存前两个元素，nil后面的元素就会被舍弃,这种情况，就可以使用NSNull实现：

```
NSArray *arr = [NSArray arrayWithObjects:@"wang",@"zhang",[NSNull null],@"zhi"]; 
```

*** '\0'、'0'、0 的区别***

'\0': 是一个转义字符，它对应的ASCII码值是0,本质就是0, 常用于表示字符串的结束标志,以判断字符串有没有到头

'0' : 是一个字符，它对应的ASCII码值是48，本质是48

0 : 是一个int类型的数字，本质就是0



