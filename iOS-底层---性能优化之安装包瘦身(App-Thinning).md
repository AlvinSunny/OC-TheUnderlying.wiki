
安装包：程序编译打包后的文件；比如：iOS平台的`IPA`文件, 主要由`可执行文件`和`资源文件`组成，资源文件包括`图片`、`音频`、`视频`等固定资源

安装包过大的会有什么缺点 ？

1. 下载时耗费多余的流量，占用更大的手机内存空间
2. 超过一定限制会被禁止安装
3. 4G网络不支持下载超过`200MB`的APP !

>关于构建版本文件大小苹果小哥哥是这么说的 ！！！！

对于 iOS 和 Apple tvOS App，请验证您的 App 在支持的操作系统中不超过文件大小的上限。您 App 的完整未压缩大小不得超过 `4GB`。Apple Watch App 不得超过 75MB。此外，每个 Mach-O 可执行文件（例如，app_name.app/app_name）不得超过这些文件大小的上限。

要了解如何计算内存用量，请参阅 `Memory Usage Performance Guidelines`（《内存使用性能准则》）中的“[Viewing Virtual Memory Usage（查看虚拟内存使用情况）](https://developer.apple.com/library/content/documentation/Performance/Conceptual/ManagingMemory/Articles/VMPages.html)”。

|  |
| --- |

![可执行文件大小.png](https://upload-images.jianshu.io/upload_images/4068785-b720a618e9b9320c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

`Architecture Slice`（架构片段）是针对特定架构的胖二进制布局文件的一部分。例如，一个胖二进制文件可能会包含针对 32 位和 64 位架构的片段。

**优化思路:**
- 采取无损压缩
[ImageOptim](https://link.jianshu.com?t=https://github.com/ImageOptim/ImageOptim)是一款优秀的无损图片压缩工具，它通过优化压缩参数，移除无用的文件元数据和不必要的颜色配置来实现图片的无损压缩。
压缩完之后效果还是很明显的，可能是美术提供之前没压缩过(哭脸状），Assets.xcassets文件夹压缩效果
如下：

![image](//upload-images.jianshu.io/upload_images/4239822-19ee73f023f943a0.png?imageMogr2/auto-orient/strip|imageView2/2/w/830)

但发现实际生产的安装包体积没有变小，因为`COMPRESS_PNG_FILES`和`STRIP_PNG_TEXT`设置成了YES，Xcode会重新压缩一次图片，但是压缩之后的图反而比ImageOptim处理之后的图更大。改成NO就能让项目中的PNG保持不变。

- 图片管理用 `Assets.xcassets`
主要有两个方式管理图片，一种是在项目中添加文件夹存放，另一种是放在Assets.xcassets管理。推荐使用Assets.xcassets管理，因为它会把里边的所有 png 格式的图片压缩成一个Assets.car文件，压缩比率比其他方式管理图片要高，大大减少图片体积。

- 去除没有用到的资源 [LSUnusedResources](https://github.com/tinymind/LSUnusedResources)
- 把所需资源存储在服务端，安装成功后；通过网络下载缓存到本地

**可执行文件瘦身思路:**

- 编译器优化
  1. `Strip Linked Product`、`Make Strings Read-Only`、`Symbols Hidden by Default` 设置为`YES` ；目前Xcode已经默认打开了，老项目需注意
  2. 去掉异常支持，`Enable C++ Exceptions`、`Enable Objective-C Exceptions`设置为`NO`， `Other C Flags`添加`-fno-exceptions`

- 利用AppCode [https://www.jetbrains.com/objc/](https://www.jetbrains.com/objc/)  
检测未使用的代码: `菜单栏` -> `Code` - > `Inspect Code`
`AppCode`是 jetbrains 公司开发的，也可以用来开发iOS项目；不过是付费的，只有30天的试用期

- 编写LLVM插件检测出重复代码、未被调用的代码

- Xcode自带LinkMap配置
![LinkMap.png](https://upload-images.jianshu.io/upload_images/4068785-f00f8cbbf1440e13.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

`LinkMap`文件是Xcode产生可执行文件的同时生成的链接信息，用来描述可执行文件的构造成分，包括代码段（`__TEXT`）和数据段（`__DATA`）的分布情况。只要设置`Project`->`Build Settings`->`Write Link Map File`为`YES`，build完后就可以在设置的路径看到LinkMap文件了。

修改文件路径就可以拿到检测后的文件；`找到比较大的文件后，针对它进行相应的优化`

我们可以用脚本从`linkmap`中统计出每个`.o`目标文件占用的体积和每个`.a`静态库占用的体积[脚本链接](https://link.jianshu.com?t=https://gist.github.com/bang590/8f3e9704f1c2661836cd)】

- 借助第三方工具LinkMap文件:   [https://github.com/huanxsd/LinkMap](https://github.com/huanxsd/LinkMap)  

- 静态库瘦身

项目中多少都会引入一些第三方静态库，比如交友项目中引入了第三方分享库，通过`lipo`工具可以查看支持的指令集，比如查看微信SDK

```
lipo -info libWeChatSDK.a          
Architectures in the fat file: libWeChatSDK.a are: armv7 armv7s i386 x86_64 arm64 
```
i386,x86_64,这不是模拟器的指令集么？去掉看能不能减少体积？armv7可以兼容armv7s，armv7s也可以删了，只保留armv7和arm64

```
lipo libWeChatSDK.a -thin armv7 -output libWeChatSDK-armv7.a
lipo libWeChatSDK.a -thin arm64 -output libWeChatSDK-arm64.a
lipo create libWeChatSDK-armv7.a libWeChatSDK-arm64.a -output libWeChatSDK-device.a

ls -ll
-rw-r--r--  1 Vic  staff   5957080 Jan  6 14:40 libWeChatSDK-device.a
-rw-r--r--  1 Vic  staff  14410376 Nov 25 11:53 libWeChatSDK.a
```
由原来的14.4M降低到6M！少了一半多。如果把所有的静态库都只保留armv7和arm64安装包体检岂不是大大减少了~！

**解决模拟器无法使用**

删掉了`i386`和`x86_64`后模拟器将可能无法正常运行，目前想到的解决方法，有更好的方案请告诉我！

如果是手工添加静态库的话可以在发布前将静态库替换

如果用 `Cocoapods`管理可以使用两份podfile文件，一份包含模拟器指令集一份不包括，发布的时候更换podfile文件即可；或者用同一份podfile，分别配置环境设置库
```
pod libWeChatSDK:configurations => ['Debug']
pod libWeChatSDK-device:configurations => ['Release']
```

`protocolbuf`精简

由于历史原因项目中用的`protocolbuf`还是C++版本了，在3.0版本官方已经出了OC版本并提供了生成工具，官方生成的文件大小只有现在的1/4，代码行数大概是现在的1/10。


总结：

![安装包瘦身.png](https://upload-images.jianshu.io/upload_images/4068785-edd9ef1f6abbb8bc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

[iOS 底层 - 性能优化之CPU、GPU](https://www.jianshu.com/p/f370f5825bfa)

[iOS 底层 - 性能优化之启动和电池能耗](https://www.jianshu.com/p/490a9295ca61)


也可以参考官方给出的[方案](https://help.apple.com/xcode/mac/current/#/devbbdc5ce4f)
