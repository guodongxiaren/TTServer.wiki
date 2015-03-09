包含一个*“（套接字）事件调度器”*`CEventDispatch`类。
>####注意  
>此部分代码在阅读的时候存在交叉包含：`EventDispatch.cpp`文件包含了`BaseSocket.h`，
而`BaseSocket.cpp`中又包含了`EventDispatch.h`。这样包含实际上没有错误，但是阅读源码的时候有些麻烦，请注意。

##CEventDispatch
该类使用了*懒汉式*的**单例模式**。