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

##ImPduBase.h
（Pdu应该是**协议数据单元**或**分组数据单元**的缩写）

用宏和大量的枚举定义了许多常量。其次是12个结构体类型和一个类。
###结构体
|结构体类型|描述
|----|---
|user_info_t|用户信息
|client_user_info_t|客户端用户信息
|department_info_t|部门信息
|client_department_info_t|客户端部门信息
|user_stat_t|用户状态
|client_user_stat_t|客户端用户状态
|user_conn_stat_t|用户连接状态
|server_msg_t|服务端消息类型
|UserUnreadMsgCnt_t|用户当前未读消息
|ip_addr|ip地址
|svr_ip_addr|服务端ip地址
|PduHeader_t|pdu报头

### 类
- CImPdu
  - m_buf : CSimpleBuffer
  - m_incoming_buf : uchar_t*
  - m_incoming_len :	uint32_t		
  - PduHeader_t : m_pdu_header;		
