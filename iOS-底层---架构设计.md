
## 何为架构 ？

架构即`Architecture`, 是`软件开发中`的`设计方案`,它可大可小，小到`类与类之间的关系`、`模块与模块之间的关系`,大到`客户端`与`服务端`之间的关系,这些都可以认为是一种架构设计方案

[iOS的Cocoa框架](https://www.jianshu.com/p/e42765e8bc55)

### 经常听到的架构名词

`MVC`、`MVP`、`MVVM`、`VIPER`、`CDD`、`三层架构`、`四层架构`等等

>`Apple`官方的MVC设计

<img width="699" alt="image" src="https://user-images.githubusercontent.com/18325280/190673870-8d5e75b4-6129-4200-b262-bc5ddb9951ef.png">

`M`：数据模型  `V`: 视图View  `C`: 控制器
1. 控制器可以创建View，并显示出来
2. View内部的事件响应可以交给控制器来处理，比如按钮的点击事件
3. 控制器可以通过发出网络请求或从数据库缓存中获取数据，数据发生了改变控制器是可以知道的；会拿到View的属性控件把数据赋值给它显示
4. 控制器相当于是数据和视图之间的桥梁；数据模型和View是互相不知道的; 这种设计方案最经典案例：`UITableView` 、`UICollectionView`

**优点:**

View和Model解耦，可重用

View不依赖数据模型，可以拿到任何地方使用；简称`万能View`

Model不依赖View，可以重复利用，可以独立拿出来使用

**缺点:**

- 厚重的Controller难以维护,Controller 层是app的中枢机构，协调模型和视图之间的所有交互,其不仅管理所拥有的视图的视图层次结构，还要响应视图的用户交互操作等等，同时往往也会充满Model层模型逻辑以及View层业务逻辑等等的“胶水代码”。 厚重的Controller 正是由于大量的代码被放进 UIViewController，导致他们变的相当臃肿，一个 UIViewController里的代码成千上万行的事并不是前所未见的;对于厚重的Controller，由于其庞大的规模往往很难维护；包含几十个属性，使他们的状态难以管理；遵循许多协议，导致协议的响应代码和Controller的逻辑代码混淆在一起。行业中对这种控制器有个专业词汇Massive ViewControler（臃肿的视图控制器）

- Model层过于单薄,我们通常会在Model层定义数据成员属性，由于无需再手动管理释放变量，Model层既没有对象的构造，也没有复杂的业务处理，implementation基本上都是空的。然而根据 [Apple MVC](https://links.jianshu.com/go?to=https%3A%2F%2Fdeveloper.apple.com%2Flibrary%2Farchive%2Fdocumentation%2FGeneral%2FConceptual%2FDevPedia-CocoaCore%2FMVC.html)
文档的描述，Model应包括操作和处理该数据的逻辑和计算，其业务逻辑不应被拖入到Controller

- 较差的可测试性,这一点一方面是因为Cocoa框架里的Controller层，就是我们最熟悉的UIViewController和UIView是天然耦合的，很多UIView的生命周期方法都存在于UIViewController，另一方面我们很多时候也习惯于把UI操作甚至初始化操作放在UIViewController里，导致UI和业务逻辑混杂在一起。当你想对业务逻辑编写单元测试的时候，分离这些成分的单元测试成了一个艰巨的任务，因此大多数人选择忽略这个任务，那就是不做任何测试;Controller 和 View 很难做到相互独立。虽然你可以把控制器里的一些业务逻辑和数据转换的工作交给 Model，但是你再想把负担往 View 里面分摊的时候就没办法了；因为 View 的主要职责就只是将用户的操作行为交给 Controller 去处理而已。于是 ViewController 最终就变成了所有东西的代理和数据源，甚至还负责网络请求的发起和取消

```

- (void)viewDidLoad {
    [super viewDidLoad];
    
    //1.创建视图、数据模型
    self.mvcview = [[MVCView alloc] init];
    self.mvcmodel = [[MVCModel alloc] init];
    self.mvcview.delegate = self;
    
    //2.通过网络拿取数据
    [self.mvcmodel updateData];
    
    //3.设置数据到视图view
    [self.mvcview viewWithName:self.mvcmodel.name];
    
}


- (void)didSelectView:(MVCView *)view {
    
    //以下只是举例....

    //1.收到MVCView事件代理回调
    
    //2.请求网络拿到新的数据
    [self.mvcmodel updateData];
    
    //3.把最新的数据显示到view
    [self.mvcview viewWithName:self.mvcmodel.name];

}

```

>`MVC`变种

1. 控制器可以创建View，并显示出来
2. View内部拥有模型，View内部的事件响应可以交给控制器来处理，比如按钮的点击事件
3. 控制器可以通过发出网络请求或从数据库缓存中获取数据，接下来会把模型数据传给View，有View自己负责显示模型的数据

![变种MVC.png](https://upload-images.jianshu.io/upload_images/4068785-f9eb6c7d37d97f90.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**优点：**
对Controller进行瘦身，将View内部的细节封装起来了，外界不知道View内部的具体实现

**缺点：**
失去复用的能力，View依赖于Model，换Model可能会有点麻烦，别人要用就需要把数据变成这个Model传递

```

- (void)viewDidLoad {
    [super viewDidLoad];
    
    //1.创建视图、数据模型
    self.mvcview = [[MVCView1 alloc] init];
    self.mvcmodel = [[MVCModel1 alloc] init];
    self.mvcview.delegate = self;
    
    //2.通过网络拿取数据
    [self.mvcmodel updateData];
    
    //3.把数据模型给到视图view
    [self.mvcview viewWithModel:self.mvcmodel];
    
}

- (void)didSelectView:(MVCView1 *)view {
    
    //1.收到MVCView事件代理回调
    
    //2.请求网络拿到新的数据
    [self.mvcmodel updateData];
    
    //3.把最新的数据显示到view
    [self.mvcview viewWithModel:self.mvcmodel];

}

```

> MVP

MVP是对MVC方案的一种优化,其主要目的是将放在controller中的业务逻辑抽离出来，让UIView/UIViewController整合成view层，只负责页面布局和交互相关功能,从而减轻UIViewController的负担;

<img width="680" alt="image" src="https://user-images.githubusercontent.com/18325280/190674139-24cb291e-0c91-4c6a-95f9-c1f722ed2352.png">

- `Model层`: 数据层或者负责处理数据的[数据接口层](https://links.jianshu.com/go?to=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FData_access_layer) 
- `View层`: 展示层,对于 iOS 来说所有以UI开头的类基本都属于这层; View/UIViewController
- `Presenter层`: 作为中间人，负责协调其他层之间的逻辑;一般来说，当用户对view有操作是它负责去修改相应的数据,当数据的值发生变化时它负责去更新view; 但是复杂业务场景下建议把真实的业务分发给各个不同的业务类去实现，persenter真正发挥`主持人`的角色(就像一档节目中主持人一般都只动嘴不动手)

在1996年被提出发展到现在已经出现好多变种,这里介绍一种目前比较多人使用的规范:

- view层是由UIViewController和UIView共同组成
- view层发生的事情自己不能处理时一般都委托Persenter层来帮忙"实现"
- Persenter层拥有对view层交互的逻辑
- Persenter层跟model层通信，并将数据交付给view层
- Persenter不需要依赖UIKit
- view层是单一，因为它是被动接受命令没有主动能力

简单的逻辑关系解读:

1、控制器内部拥有presenter，负责初始化presenter
2、 presenter专门来处理业务逻辑，可以声明一个弱指针指向控制器；presenter内部操作分三步：
- 创建View 给控制器显示
- 加载模型 ：网络请求或本地缓存
- 将模型数据给View显示

**优点**

- 复用性强,Presenter和View之间通过抽象方法交互，同样的业务逻辑可以很方便复用
- 对Controller进行瘦身，部分业务逻辑处理由presenter实现; 同时Controller可以拥有多个presenter切换
- 职责划分清晰, 业务逻辑划分到Presenter和Model，View只负责页面交互，从而降低耦合度
- 可测性强，基于一个功能简单的View层，可以测试大多数业务逻辑

**缺点**

- 代码量会比普通的MVC要大
- Presenter和view的耦合较多,由于对视图的渲染放在了Presenter中，所以视图和Presenter的交互会过于频繁。还有一点需要明白，如果Presenter过多地渲染了视图，往往会使得它与特定的视图的联系过于紧密。一旦视图需要变更，那么Presenter也需要变更了


```

@interface MVPViewController ()

@property (nonatomic, strong) MVPPresenter   *presenter;

@property (nonatomic, strong) MVPPresenter   *presenter1;

@end

@implementation MVPViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.presenter = [[MVPPresenter alloc] initWithController:self];

}

//MVPPresenter代理 跳转到其他页面去

@end

MVPPresenter.h.m

@interface MVPPresenter () <MVPViewDelegate>

@property (nonatomic, weak) UIViewController *controller;

@end

@implementation MVPPresenter

- (instancetype)initWithController:(UIViewController *)controller {
    
    if (self = [super init]) {

        //1.创建视图、数据模型
        MVPView *mvpview  = [[MVPView alloc] init];
        MVPModel *mvpmodel = [[MVPModel alloc] init];
        [controller.view addSubview:mvpview];
        self.controller = controller;
        mvpview.delegate = self;
        
        //2.通过网络拿取数据
        [mvpmodel updateData];
        
        //3.设置数据到视图view
        [mvpview  viewWithName:mvpmodel.name];
    
    }
    
    return self;

}

//MVPViewDelegate
- (void)didSelectView:(MVPView *)view {
    
    //以下只是举例....
    
    //1.收到MVCView事件代理回调
    
    //2.请求网络拿到新的数据
    MVPModel *mvpmodel = [MVPModel new];
    [mvpmodel updateData];
    
    //3.把最新的数据显示到view
    [view viewWithName:mvpmodel.name];

}


```

> MVVM

和MVP相似，最大不同在于`MVVM`是通过`属性监听绑定`的方式相互协作

`M`:数据 `V`: View/ViewController   `VM`: 处理绑定和显示并处理相关业务

1. 控制器内部拥有VM,负责初始化VM; 可以持有多VM

2. VM专门来业务逻辑，可以声明一个弱指针指向控制器；VM内部操作分三步：

- 创建View给控制器显示，View也声明一个指针指向VM,即View拥有VM，并监听VM属性`model`的改变, facebook推出的[FBKVOController](https://github.com/facebookarchive/KVOController), 当然还有一个`RAC`框架可以做到，不过该框架内容比较多；需要花一些时间

- 加载模型: 网络请求或本地缓存
- 设置数据: 把获取到的数据赋值给自己的属性模型

![MVVM.png](https://upload-images.jianshu.io/upload_images/4068785-cc2c6600bf28b3cb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

MVVM的通讯关系:

- View/ViewController与Model是不直接通讯的
- View/ViewController只与ViewModel存在绑定关系
- Model只与ViewModel通讯

<img width="823" alt="image" src="https://user-images.githubusercontent.com/18325280/190677255-54ca1220-ccb2-4d25-b442-022210ba9eee.png">

**优点:**

- 低耦合: View可以独立于Model变化和修改，一个viewModel可以绑定到不同的View上
- 可重用性: 可以把一些视图逻辑放在一个viewModel里面,让很多view重用这段视图逻辑
- 对Controller进行瘦身，部分业务逻辑处理由VM实现，同时Controller可以拥有多个VM切换

**缺点:**

- 代码量会比普通的MVC要大
- view监听viewModel的改变,复杂的业务逻辑下处理多有不便;vm会跟model有较多的重合属性
- 数据绑定使得Bug很难被调试
- 对于过大的项目，数据绑定需要花费更多的内存

```

@interface MVVMViewModel () <MVVMViewDelegate>

@property (weak, nonatomic) UIViewController *controller;
@property (copy, nonatomic) NSString *name;

@end

@implementation MVVMViewModel

- (instancetype)initWithController:(UIViewController *)controller {
    
    if (self = [super init]) {
        
        self.controller = controller;
        
        //1.创建View
        MVVMView *mvvmView = [[MVVMView alloc] init];
        mvvmView.delegate = self;
        mvvmView.viewModel = self;
        
        [controller.view addSubview:mvvmView];
        
        //2.加载模型数据
        MVVMModel *mvvmModel = [[MVVMModel alloc] init];
        
        //3.设置数据
        self.name = mvvmModel.name;
        
    }
    return self;
}

//MVVMViewDelegate
- (void)didSelectView:(MVVMView *)view {
    
    //以下只是举例....
    
    //1.收到MVCView事件代理回调
    
    //2.请求网络拿到新的数据
    MVVMModel *mvvmmodel = [MVVMModel new];
    [mvvmmodel updateData];
    
    //3.把最新的数据显示到view
    self.name = mvvmmodel.name;

}

MVVMView.m
- (void)setViewModel:(MVVMViewModel *)viewModel
{
    _viewModel = viewModel;
    
    __weak typeof(self) waekSelf = self;
    [self.KVOController observe:viewModel keyPath:@"name" options:NSKeyValueObservingOptionNew block:^(id  _Nullable observer, id  _Nonnull object, NSDictionary<NSKeyValueChangeKey,id> * _Nonnull change) {
        waekSelf.nameLabel.text = change[NSKeyValueChangeNewKey];
    }];
    
}

```

注意:虽然MVP和MVVM大体架构方式相似，但对于view交互是有明显区别的;MVP中Persenter跟View是通过协议通信,MVVM中view和viewmodel是用过"KVO技术监听属性变化"来完成通信

> 分层架构

**比较成熟的有三层架构和四层架构**

分层的基本思路：
一般来说是把项目中的所有类，不管是控制器、View、model、工具类等对它们采用分层的设计，每层只需要专注自己的事情不需要关系其他层怎么做

### 三层架构设计：应用层、业务层、数据层

- 应用层：界面相关的如：控制器、View控件， MVC、MVP、MVVM都是属于该范畴

- 业务层：处理业务逻辑，比如商城应用的购物车业务、结算业务
- 数据层：网络请求获取数据、本地数据库

### 四层架构设计：应用层、业务层、网络层、本地数据层

- 应用层：界面相关的如：控制器、View控件，MVC、MVP、MVVM都是属于这个范畴

- 业务层：处理业务逻辑，比如商城应用的购物车业务、结算业务

- 网络层：网络请求获取数据

- 本地数据层：本地数据库

不管三层架构还是四层架构也好主要的还是依托项目的业务，做出合适的选择，没有最好只有只有最合适 ！

![四层架构.png](https://upload-images.jianshu.io/upload_images/4068785-a122171e2a0dfc6a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

>组件化架构

组件化要求: 不能出现横向依赖，不能出现反向依赖；

当出现横向依赖时考虑把组件下沉，以保证能够实现解耦合；即编程原则中的`依赖倒置原则`

反向依赖: 下层不能依赖上层，上层可以依赖下层；这是单向的依赖；即编程原则中的`迪米特原则`

随着移动互联网的不断发展，很多程序代码量和业务越来越多，现有架构已经不适合公司业务的发展速度了，很多都面临着重构的问题。
在公司项目开发中，如果项目比较小，普通的单工程+MVC架构就可以满足大多数需求了。但是像淘宝、蘑菇街、微信这样的大型项目，原有的单工程架构就不足以满足架构需求了。

就拿淘宝来说，淘宝在13年开启的“All in 无线”战略中，就将阿里系大多数业务都加入到手机淘宝中，使客户端出现了业务的爆发。在这种情况下，单工程架构则已经远远不能满足现有业务需求了。所以在这种情况下，淘宝在13年开启了插件化架构的重构，后来在14年迎来了手机淘宝有史以来最大规模的重构，将其彻底重构为组件化架构。

将每个模块作为一个组件并且建立一个主项目，这个主项目负责集成所有组件；这样的方式被称为组件化 ！
进行组件化开发后，可以把每个组件当做一个独立的app，每个组件甚至可以采取不同的架构，例如分别使用MVVM、MVC、MVCS等架构。

当下组件化大多是基于CocoaPods实现组件化架构，利用中间件来完成组件之间通信，在CocoaPods中可以通过podfile很好的配置各个组件，包括组件的增加和删除，以及控制某个组件的版本。使用CocoaPods的原因，很大程度是为了解决大型项目中，代码管理工具merge代码导致的冲突。并且可以通过配置podfile文件，轻松配置项目。

注意：在组件化架构是需要进行分层的，这其中有分层架构的思想在里面；层这个概念是用来区分组件的职能的，在项目越做越大的过程中分层的思想就变得非常重要；不然大家会把一个项目理解成一团麻，没有清晰的划分对未来的扩展和优化非常不利

[浅谈对组件化方案的理解](https://github.com/AlvinSunny/OC-TheUnderlying/wiki/浅谈对组件化方案的理解)

## 架构和设计模式的关系

- 设计模式即 `Design Pattern`,是一套被反复使用、代码设计经验的总结；使用设计模式的好处是：可重用代码、让代码更容易被他人理解、保证代码可靠性、高效解决问题；一般与编程语言无关，是一套比较成熟的`编程思想`

- 和架构相比概念上会小一些，设计模式是策略，架构模式是战略

### 设计模式

设计模式可以被分为三大类: `创建型模式`、`结构型模式`、`行为型模式`

创建型模式：对象实例化的模式，用于解耦随想的实例化过程； 常见的有：`单利模式`、工厂模式等

结构型模式：把类或对象结合在一起形成一个更大的结构；常见的有：`代理模式`、适配器模式、组合模式、装饰模式等

行为型模式：类或对象之间如何交互，及划分责任和算法；常见的有：`观察者模式`、命令模式、责任链模式、订阅者模式等

以上设计模式OC用到的不是很多，像java语言的设计模式就有23种

### 软件设计的六大原则(SOLID原则)

- 单一职责原则: 表明对一个类的设计上其责任应该单一的，举例: 一台机器生产面包就生产面包,不要即生产面包又生产油条
- 开闭原则: 一个类应该对扩展开放，对修改关闭；类设计出来后其核心应该固定，别人可以补充 但不能改变我本身的职能
- 里是替换原则: 派生的子类应该可以替换父类，能够做到无缝衔接
- 接口隔离原则: 接口功能要单一, 不要在一个接口上根据不同入参实现多个功能
- 依赖倒置原则: 实体可以依赖抽象，抽象不能依赖实体
- 迪米特原则: 高内聚、低耦合

[浅谈设计模式、SOLID原则、封装、多态、继承](https://github.com/AlvinSunny/OC-TheUnderlying/wiki/浅谈设计模式、SOLID原则、封装、多态、继承)

### 推荐

数据结构与算法 严蔚敏，《数据结构》

<img width="669" alt="image" src="https://user-images.githubusercontent.com/18325280/189058854-8cd9a315-f524-4f29-a59a-80cadcefb94c.png">

[大话数据结构与算法](https://links.jianshu.com/go?to=https%3A%2F%2Fpan.baidu.com%2Fs%2F1lEOqLGy7CwLZ90iI5ASPNg) 提取码: f2ux

<img width="614" alt="image" src="https://user-images.githubusercontent.com/18325280/189058917-3953f69a-5619-474a-a6d9-56178505f34a.png">

网络

<img width="551" alt="image" src="https://user-images.githubusercontent.com/18325280/189058977-c88aa476-1006-403d-8391-46a1f27c8c2d.png">

[HTTP权威指南电子书](https://links.jianshu.com/go?to=https%3A%2F%2Fpan.baidu.com%2Fs%2F1wn3iv6SJ04PKFDtvBDNusw) 提取码: bsji

《TCP/IP详解卷1：协议》：买第一本就好

<img width="644" alt="image" src="https://user-images.githubusercontent.com/18325280/189059037-647bb669-9192-4caf-aacf-b7fe0ee288da.png">

[TCP/IP详解卷1、2、3 电子书](https://links.jianshu.com/go?to=https%3A%2F%2Fpan.baidu.com%2Fs%2F18X1sgo2BxhW_toxgwcvA2g) 提取码: 35ei

