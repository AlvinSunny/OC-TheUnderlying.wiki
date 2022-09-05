- 类的底层结构
![类的底层结构.png](https://upload-images.jianshu.io/upload_images/4068785-37d76d95dbb968f2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- [缓存列表](https://www.jianshu.com/p/f5ff6ce035e2)
```
struct bucket_t {
cache_key_t  _key; //SEL作为key  如: _key --> @selecter(test)
IMP _imp;   //函数的内存地址       如: _imp --> test 方法的地址
}
struct cache_t {
struct bucket_t   *_buckets; //散列表
mask_t   _mask;   //散列表的长度减一；_mask的值是随着存储的增加会发生变化，当内存空间用完了就会扩容（变为原来空间的两倍），扩容后清空缓存，再来一遍
mask_t _occupied; //已经缓存的方法数量
}
```

- [ISA指针的底层结构](https://www.jianshu.com/p/4cfd9c05dbb7)
```
位域宏定义(真机环境arm64)
# if __arm64__
#   define ISA_MASK        0x0000000ffffffff8ULL
#   define ISA_MAGIC_MASK  0x000003f000000001ULL
#   define ISA_MAGIC_VALUE 0x000001a000000001ULL
#   define ISA_BITFIELD                                                      \
     uintptr_t nonpointer        : 1; 拿二进制的1位来存储  \
     uintptr_t has_assoc         : 1;                                       \
     uintptr_t has_cxx_dtor      : 1;                                       \
     uintptr_t shiftcls          : 33; /*MACH_VM_MAX_ADDRESS 0x1000000000*/ \
     uintptr_t magic             : 6;                                       \
     uintptr_t weakly_referenced : 1;                                       \
     uintptr_t deallocating      : 1;                                       \
     uintptr_t has_sidetable_rc  : 1;                                       \
     uintptr_t extra_rc          : 19
#   define RC_ONE   (1ULL<<45)
#   define RC_HALF  (1ULL<<18)
```

- [实例对象的底层结构](https://www.jianshu.com/p/ac7349e93a94)
![实例对象.png](https://upload-images.jianshu.io/upload_images/4068785-2ae404e5e10df23a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- [类对象的底层结构](https://www.jianshu.com/p/50e9cdcd3ed8)
![类对象.png](https://upload-images.jianshu.io/upload_images/4068785-cfdaa6b30838a585.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- [元类对象的底层结构](https://www.jianshu.com/p/22b9916bf067)
![元类对象.png](https://upload-images.jianshu.io/upload_images/4068785-796b54d4a0c2fc55.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

[关联对象](https://www.jianshu.com/p/dbb18c5eff94)
![关联对象.png](https://upload-images.jianshu.io/upload_images/4068785-a1237ba45675ccc3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

[SideTable](https://www.jianshu.com/p/b384c9725970)
![SideTable.png](https://upload-images.jianshu.io/upload_images/4068785-f3807e3bead2d084.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
[内存管理之weak指针](https://www.jianshu.com/p/8c6718030d64)

[自动释放池](https://www.jianshu.com/p/a233455b76f3)

线程池
线程池能有效的处理多个线程的并发问题，避免大量的线程因为互相强占系统资源导致阻塞现象，能够有效的降低频繁创建和销毁线程对性能所带来的开销。真正线程池的实现是通过ThreadPoolExecutor，ThreadPoolExecutor通过配置不同的参数配置来创建线程池
[参考1](https://blog.csdn.net/qq_34952110/article/details/78086085?utm_medium=distribute.pc_relevant_t0.none-task-blog-BlogCommendFromMachineLearnPai2-1.control&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-BlogCommendFromMachineLearnPai2-1.control)
[参考2](https://blog.csdn.net/u012360598/article/details/41925047)

[atomic之PropertyLock](https://www.jianshu.com/p/9dce1d4b2e0a)
