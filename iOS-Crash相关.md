# iOS Crash 相关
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
