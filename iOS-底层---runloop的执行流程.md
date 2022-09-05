
##来看看RunLoop在main函数中调用

```
int main(int argc, char * argv[]) {
    @autoreleasepool {
        //在这里可以直观的看到关于RunLoop的启动
        return UIApplicationMain(argc, argv, nil, NSStringFromClass([AppDelegate class]));
    }
}
```

<sub>`RunLoop的底层实现是纯C语言的；`</sub>

- 官方给出的流程图

![官方流程图@2x.png](https://upload-images.jianshu.io/upload_images/4068785-b7b757f8261fefc4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 详细的执行过程

![执行过程@2x.png](https://upload-images.jianshu.io/upload_images/4068785-19a2f74efcfcb89d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

<sub>

- `RunLoop`通知监听器说：唉那谁！我要进入`Loop`做事情了哦，你小心点
- (进入`Loop`之后)通知监听器说：唉胖妞，`Timers`有东西啊，我待会要处理一下了哟 ! 你做好准备
- 擦擦汗！`Sources`里怎么也有东西 ？通知监听器：哼！我待会要去处理`Sources`咯 ！
- 呀`Blocks`里怎么也有东西，真麻烦 ！嗨 还是搞一搞吧，先从你开始！谁让`RunLoop`提供了`CFRunLoopPerformBlock`服务呢
- `Blocks`完了哈 ！再凑凑`Sources` 中的`Source0`有东西没，如果有顺便搞搞，说不定那个小伙还会加`Blocks`进去呢，有的话还需要再次处理下`Blocks`
-`Source0`完事该`Source1`咯，先判断一下`Source1`在不在，有情况我就先不睡，处理完再睡吧 ！不在我就睡觉去.......
- 终于完事，通知监听器：唉我睡觉咯！
- 谁叫我......嗯 ？ 看看是哪个 ？`timer `、`GCD `、`Source1` 你们三个谁找我，好吧好吧起来了起来了 ！嘿监听器 我起来搞一搞 ！ 放心不会耽误事的
- 哎 忙一天了 看看`Blocks`有事没事，有了就也处理下吧
- 我去！还有事啊，罢了罢了；
    - 不退出呀 ？哦那`重新从Timers`开始吧，这样比较科学
    - 要退出啊，那好说
- 你要退出 ？是切换模式吗，还是线程要销毁 ？还是程序关闭了 ？都可以都可以退的 ！！！`唉唉唉  你切换模式是要回到第一步的哟，别走错屋了！`其他都拜拜吧， 下班咯


注意：`主线程的RunLoop只有在程序真正关闭时才会结束 ！`

</sub>
