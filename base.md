##ostype.h
定义了很多数据类型，为跨平台打下基础
##UtilPdu.h
###类
- CSimpleBuffer
  - m_buffer :uchar_t*
  - m_alloc_size :unit32_t
  - m_write_offset :uint32_t
- CByteStream
  - m_pSimpBuf :CSimpleBuffer*
  - m_pBuf :uchar_t*
  - m_len :uint32_t
  - m_pos :uint32_t
- CPduException
  - m_module_id :uint32_t
  - m_command_id :uint32_t
  - m_error_code :uint32_t
  - m_error_msg :string

###函数
- idtourl
- urltoid

##util.h
###类
- CThread
  - m_thread_id :pthread_t
- CEventThread :CThread
  - m_bRunning :bool
- CThreadLock
  - m_mutex :pthread_mutex_t
  - m_mutexattr :pthread_mutexattr_t
- CFunLock
  - m_lock :CThreadLocak*
- CRefObject
  - m_refCount :int
  - m_lock :CThreadLock*
- CStrExplode **将字符串按指定分隔符分割并存入字符串数组**
  - m_item_cnt :uint32_t
  - m_item_list :char**
 
|函数|描述
|----|---
|logger|日志生成器：自动创建并编写日志文件。当日志文件超过限定大小时则新建一个日志文件
|get_tick_count|返回毫秒数：将timeval结构中的`秒数*1000+微秒数/1000`的值返回
|util_sleep|跨平台休眠函数（粒度为毫秒）