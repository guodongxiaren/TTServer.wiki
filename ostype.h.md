该文件是该项目第一文件——所有文件之首。
##主要内容
- 包含各种系统头文件
- 为Windows平台定义（typedef）了Linux平台下的数据类型，为跨平台打下基础
- 使用`#define`、`const`、`enum`定义了一些常量
- 一个函数指针类型`callback_t`

###callback_t
```c
typedef void (*callback_t)(void* callback_data, 
        uint8_t msg, uint32_t handle, void* pParam);
```
