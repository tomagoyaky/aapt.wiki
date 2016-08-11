# NDK中的常见模块的编译方法  
## 参考:  
>_0x01_ [Android源码编译指定模块的三种方法](http://blog.chinaunix.net/uid-29140689-id-4043097.html)

## 编译框架层和系统运行库源码
> 对于框架层和系统运行库，需要查看LOCAL_MODULE变量。以frameworks包中的源码为例，在终端中运行以下命令：  
`$find  frameworks -name Android.mk | grep androidfw`  
得到结果:frameworks/base/libs/androidfw/Android.mk   
`$cat frameworks/base/libs/androidfw/Android.mk | grep LOCAL_MODULE`  
得到结果:LOCAL_MODULE:= libandroidfw  
`$make libandroidfw`  