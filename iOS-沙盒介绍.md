先简单介绍一下什么是沙盒：你可以简单理解成为一个目录，这个目录的改动不会对操作系统造成任何损失。（[这里也有一点点介绍](http://www.cnblogs.com/zhanggui/p/4423438.html)）

> 看看苹果的沙盒目录：

<img width="691" alt="image" src="https://user-images.githubusercontent.com/18325280/188378032-3ee47df2-49f6-4cdc-86ab-ca77ac08fe3a.png">

<img width="692" alt="image" src="https://user-images.githubusercontent.com/18325280/188378207-56464f25-7630-4a95-aa5f-887489214d22.png">

> 再附一张苹果官方的图, 一个iOS app操作都是在自己的沙盒中进行的

<img width="677" alt="image" src="https://user-images.githubusercontent.com/18325280/188378345-befba019-a5c9-4ad6-9a78-38e05e2e589f.png">

首先：

Deveices，里面是各种的模拟器设备。

然后随便找一个模拟器设备。里面的data是里面的数据。然后Container里面Data中有一个Application就是该设备的安装软件。

我们可以看到里面有好多个（就算我们Reset Content and Settings，也会有。因为里面有设备自带的软件，例如通讯录，地图等。）。

随便打开一个就可以看到里面某个程序包括三个目录：

Documents

Library:又包括Caches和Preferences

temp

其中的

Documents只有用户生成的文件、其他的数据以及程序程序不能创建的文件，这里的数据通过iCloud自动备份。我们录制的音频和拍照的图片都可以放到这里。

Library:可以重新下载或者重新生成的数据应该保存在Library的caches目录中。这里用于盛放缓存。

tmp：是临时使用的数据。iCloud不会自动备份这些文件，这些数据使用完后要随时删除，避免占用用户设备空间。

通过上面这个方法可以得到：

也就是Documents的路径.

还可以得到通过下面的方法：

得到如下结果：

故名思议，我们通过NSHomeDirectory得到了该安装软件的目录。（里面就包括Documents/Library/temp）

苹果官方介绍的是返回用户的或者应用程序的家目录，依赖于平台。



再来看一下如何取得Caches目录路径的方法：

返回结果：

最后看一下如何获取tmp目录：

返回结果：

--------------------------------------------------------------------大概就这么多吧--------------------------------------------------------------------

NO ,NO ,NO看看苹果官方的说明吧：

AppName.appThis is the app’s[bundle](https://github.com/AlvinSunny/OC-TheUnderlying/wiki/_new?wiki%5Bname%5D=_Footer). This directory contains the app and all of its resources.

You cannot write to this directory. To prevent tampering, the bundle directory is signed at installation time. Writing to this directory changes the signature and prevents your app from launching. You can, however, gain read-only access to any resources stored in the apps bundle. For more information, see the[Resource Programming Guide](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/LoadingResources/Introduction/Introduction.html#//apple_ref/doc/uid/10000051i)

The contents of this directory are not backed up by iTunes. However, iTunes does perform an initial sync of any apps purchased from the App Store.

Documents/Use this directory to store user-generated content. The contents of this directory can be made available to the user through file sharing; therefore, his directory should only contain files that you may wish to expose to the user.

The contents of this directory are backed up by iTunes.

Documents/InboxUse this directory to access files that your app was asked to open by outside entities. Specifically, the Mail program places email attachments associated with your app in this directory. Document interaction controllers may also place files in it.

Your app can read and delete files in this directory but cannot create new files or write to existing files. If the user tries to edit a file in this directory, your app must silently move it out of the directory before making any changes.

The contents of this directory are backed up by iTunes.

Library/This is the top-level directory for any files that are not user data files. You typically put files in one of several standard subdirectories. iOS apps commonly use theApplication SupportandCachessubdirectories; however, you can create custom subdirectories.

Use theLibrarysubdirectories for any files you don’t want exposed to the user. Your app should not use these directories for user data files.

The contents of theLibrarydirectory (with the exception of theCachessubdirectory) are backed up by iTunes.

For additional information about the Library directory and its commonly used subdirectories, see[The Library Directory Stores App-Specific Files](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW1).

tmp/Use this directory to write temporary files that do not need to persist between launches of your app. Your app should remove files from this directory when they are no longer needed; however, the system may purge this directory when your app is not running.

The contents of this directory are not backed up by iTunes.

英语好的大神可以看一下。不好的飘过，，，，

更多请见：https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html

（2017年6月16日上午10：15更新）

近日有位开发者咨询了一个问题：将NSUserDefaults的plist删除之后再次打开app不会自动生成plist的问题。经过测试，苹果的NSUserDefaults存储数据是在Library--->Perference里面存储的，并且名字为：com.xxxx.xxxx.plist.该文件可以(开发过程中)直接被删除（通过iExplorer）。但是删除之后再次打开app是不会自动生成的，除非你重启了手机（并打开app）或者重新安装了app。这个应该是苹果的机制。而且重新生成的plist是不会包含你原来在里面存储的数据。

从AppStore上下载的程序我用工具无法查看到它的沙盒，所以也无从下手删除了。

