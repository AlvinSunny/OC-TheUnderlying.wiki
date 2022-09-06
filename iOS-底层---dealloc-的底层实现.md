> 官方给出的dealloc

<img width="657" alt="image" src="https://user-images.githubusercontent.com/18325280/188355841-e2af4838-2414-42f6-bcd9-1ec7dfe1cbc9.png">

中文对照:

<img width="600" alt="image" src="https://user-images.githubusercontent.com/18325280/188355877-69378e99-633f-40c4-8ca6-3cb31eac453f.png">

> 外部在什么情况下会触发dealloc方法？

当一个对象retain count为0 (不再有强引用指向)时会触发dealloc,注意: 直接把nil赋值给一个对象,不代表一定会触发dealloc

> dealloc 内部实现方法的调用时机又是 什么？

1 >. 如果开发者实现了dealloc方法，那么先执行dealloc方法中的代码，执行完毕后在执行内部实现

2>. 开发者并没有实现dealloc方法的情况下，直接执行系统内部方法调用

> dealloc 方法的作用是什么 ？为什么会暴露出来给开发者?

dealloc的作用就是释放当前接收器占用的内存空间，同C++中的析构函数的作用类似

暴露出来是提供给开发者重写的 ，用来释放编码过程中用到的通知、Observer 等需要手动管理释放的操作方法。

> dealloc 方法内部都做了些什么呢 ？

<img width="1603" alt="image" src="https://user-images.githubusercontent.com/18325280/188356119-5baf35f9-c08e-45ce-bf52-e1d594cbbc69.png">

来自于 Apple 官方开源代码 [objc4](https://links.jianshu.com/go?to=https%3A%2F%2Fopensource.apple.com%2Ftarballs%2Fobjc4%2F)  的源码分析

> dealloc 调用流程

1.首先调用 _objc_rootDealloc()

2.接下来调用 rootDealloc() 

3.isTaggedPointer是否是标记指针 是直接 return, 接下来会判断是否可以被直接快速释放，判断的依据主要有5个，判断是否有以下五种情况
- nonpointer        是否优化过isa指针
- weakly_reference  是否存在弱引用指向
- has_assoc         是否设置过关联对象
- has_cxx_dtor      是否有cpp的析构函数（.cxx_destruct）
- has_sidetable_rc  引用计数器是否过大无法存储在isa中

4-1.如果有以上五种任意一种，将会调用 object_dispose()方法，做下一步的处理

4-2.如果没有之前五种情况的任意一种，则可以执行释放操作，C 函数的 free()

5.执行完毕

<img width="592" alt="image" src="https://user-images.githubusercontent.com/18325280/188356365-738c028a-f290-40fe-8de2-e1c719ff85c2.png">
<img width="615" alt="image" src="https://user-images.githubusercontent.com/18325280/188356376-bb4a11bf-f1e7-4001-ab01-fc97a282466c.png">
<img width="656" alt="image" src="https://user-images.githubusercontent.com/18325280/188356388-2814a40b-8e57-4fa0-a131-fcb304f8933d.png">

> object_dispose() 调用流程


1.直接调用 objc_destructInstance()。

2.之后调用C的 free() 函数。

3.objc_destructInstance() 调用流程

1>.先判断 hasCxxDtor，是否有析构函数（析构器），要调用 object_cxxDestruct() ，释放（清除成员变量）。

2>.再判断hasAssocitatedObjects，如果有的话，要调用object_remove_associations()， 移除当前对象的关联对象。

3>.然后调用 clearDeallocating()。 

4>.执行完毕。

4.clearDeallocating() 调用流程。

0>. 判断isa是否优化过，从arm64架构开始，对isa进行了优化，变成了一个共用体（union）结构，所以结果一般是优化过了。

判断是否有弱引用或者引用计数

1>.执行 clearDeallocating_slow()。

2>.再执行 weak_clear_no_lock,在这一步骤中，会将指向该对象的弱引用指针置为 nil。

3>.接下来执行 table.refcnts.eraser()，从引用计数表中擦除该对象的引用计数。

4>.至此为止，Dealloc 的执行流程结束。

<img width="636" alt="image" src="https://user-images.githubusercontent.com/18325280/188356446-8bbc1081-ad06-4f87-a37e-ea563ff53192.png">
<img width="670" alt="image" src="https://user-images.githubusercontent.com/18325280/188356466-0ef79e06-cb58-4c02-a27a-55b5d0b6e2b3.png">

> 开发者重写dealloc后可以做什么，不可以做什么?


- 可以做：

1.从NotificationCenter removeObserver、removeKVO

2.非ARC管理的比如CFRelease, 有些需要流关闭，用了RAC持有disposable对象的可以dispose,这些都是比较常见的

3.removeGestureRecognizer, addToRunLoop 的removeFromRunLoop, dispatch_release掉自己持有的queue, 不过这些可能不是必要

- 不可以做：

1.不要调用[super dealloc],实际上想调用也调用不了。。。 ARC编译器会自动调用，写了会直接报错程序无法运行

2.不要使用点语法，建议使用_property 进行存取。因为点语法会触发setter 、getter方法，如果这些方法被重写，实现了一些不知道的操作，可能会涉及或者触发一些不应该在dealloc阶段做的事情比如对属性做了KVO监听

3.不要对self或self的成员变量/属性设置或声明弱引用，比如__weak self,设置self.tableView.delegate = self会导致崩溃；因为设置或声明弱引用会调用`weak_register_no_lock`方法, weak_register_no_lock方法中会判断self是否处于deallocating中，是就会触发_objc_fatal的断言从而崩溃

相关源码
```
id  weak_register_no_lock(weak_table_t *weak_table, id referent_id, 
                      id *referrer_id, WeakRegisterDeallocatingOptions deallocatingOptions) {

    objc_object *referent = (objc_object *)referent_id;
    objc_object **referrer = (objc_object **)referrer_id;

    if (referent->isTaggedPointerOrNil()) return referent_id;

    // ensure that the referenced object is viable
    if (deallocatingOptions == ReturnNilIfDeallocating ||
        deallocatingOptions == CrashIfDeallocating) {
        bool deallocating;
        if (!referent->ISA()->hasCustomRR()) {
            deallocating = referent->rootIsDeallocating();
        }else {
            deallocating =
            ! (*allowsWeakReference)(referent, @selector(allowsWeakReference));
        }

        if (deallocating) {
            //正在释放
            if (deallocatingOptions == CrashIfDeallocating) {
                _objc_fatal("Cannot form weak reference to instance (%p) of "
                            "class %s. It is possible that this object was "
                            "over-released, or is in the process of deallocation.",
                            (void*)referent, object_getClassName((id)referent));
            } else {
                return nil;
            }
        }
    }

    return referent_id;
}

```

`dealloc方法暴露出来的目的就是为了让开发者来处理对象实例变量以外的资源`

dealloc注意点：[为什么不能在init和dealloc函数中使用accessor方法](https://www.jianshu.com/p/a70884157bf6)

