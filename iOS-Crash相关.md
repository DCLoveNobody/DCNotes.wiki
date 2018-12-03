# iOS 内存Crash 相关
## Crash 收集
crash收集得打开dSYM文件，项目中以及Pod中`buildsetting`中的`Debug Information Format`设置为`DWARF with dSYM file`

`NSSetUncaughtExceptionHandler`设置一个回调函数，当exception发生的时候回调这个函数
```
void NSSetUncaughtExceptionHandler(NSUncaughtExceptionHandler *);

// 回调函数
static void my_uncaught_exception_handler (NSException *exception) {
    NSLog(@"%@", exception);
}

// 注册回调之前，先取出之前的，防止覆盖，使用静态变量保存
NSSetUncaughtExceptionHandler(&my_uncaught_exception_handler);
previousExceptionHander = NSGetUncaughtExceptionHandler();
NSSetUncaughtExceptionHandler(&replace_uncaught_exception_handler);

// 在自己的注册里面回调之前的hander
static void replace_uncaught_exception_handler (NSException *exception) {
    
    if (previousExceptionHander != NULL) {
        previousExceptionHander(exception);
    }
    NSLog(@"%@", exception);
}
```

## 相关博客
* [漫谈iOS Crash收集框架](https://nianxi.net/ios/ios-crash-reporter.html)

* [定位Obj-C野指针随机Crash(一)](https://blog.csdn.net/Tencent_Bugly/article/details/46277055)

* [定位Obj-C野指针随机Crash(二)](https://blog.csdn.net/Tencent_Bugly/article/details/46374401)

* [定位Obj-C野指针随机Crash(三)](https://blog.csdn.net/tangaowen/article/details/46830049)

* [fishhook](https://github.com/facebook/fishhook)

* [clibs](https://github.com/BurntSushi/clibs)

* [DLIntrospection](https://github.com/delebedev/DLIntrospection)

`NSObject`执行`dealloc`后，会调用`C`的析构函数最后`Free`掉对象的这块内存，`Free`只是给`OS`标记这段内存可以被回收，但是却不一定立即被回收，这块内存地址如果还在被使用就可能产生野指针的各种`Bug`
`dealloc`[内部原理](https://blog.sunnyxx.com/2014/04/02/objc_dig_arc_dealloc/)

`runLoop`进入休眠前会释放之前创建的`autoreleasePool`并且创建一个新的`autoreleasePool` 

`autoreleasePool`[内部原理](https://blog.sunnyxx.com/2014/10/15/behind-autorelease/)

`runLoop`[内部原理](https://blog.ibireme.com/2015/05/18/runloop/)

[内存优化](https://wetest.qq.com/lab/view/367.html)


