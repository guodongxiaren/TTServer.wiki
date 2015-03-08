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

>报文解析流程
- 通过ReadHeader()函数解析服务字段（service_id/module_id），然后通过switch语句将不同的服务交付给不同的（**私有**）服务解析函数。
- 服务解析函数的参数中有命令字段（command_id），通过解析该字段然后通过switch语句将不同的命令交付给不同的**服务-命令处理类**（new一个对象）

##CImPduClient.h
定义了CImPdu的几个子类，姑且称为**服务-命令处理类**。  
它们的构造函数的参数一般为：
- 报文（uchar_t*）
- 报文长度（uint32_t）

|子类|描述
|-----|-----
CImPduHearbeat|
CImPduMsgServRequest|
CImPduMsgServResponse|
CImPduLoginRequest|登录请求
CImPduLoginResponse|登录响应
CImPduKickUser|踢用户
CImPduClientBuddyListRequest|
CImPduClientFriendList|
CImPduClientOnlineFriendList|在线好友列表
CImPduClientFriendNotify|好友通知
CImPduClientUserStatusRequest|用户状态请求
CImPduClientUserStatusResponse|用户状态响应
CImPduClientUsersStatusRequest|
CImPduClientUsersStatusResponse|
CImPduClientMsgData|
CImPduClientMsgDataAck|
CImPduClientMsgReadAck|
CImPduClientP2PCmdMsg|
CImPduClientTimeRequest|时间请求
CImPduClientTimeResponse|时间响应
CImPduClientUnreadMsgCntRequest|当前未读消息请求
CImPduClientUnreadMsgCntResponse|当前未读消息响应
CImPduClientUnreadMsgRequest|未读消息请求
CImPduClientMsgListResponse|消息列表响应
CImPduClientAllUserRequest|所有用户请求
CImPduClientUserInfoRequest|用户信息请求
CImPduClientUserInfoResponse|用户信息响应
CImPduClientDBQueryRequest|数据库查询请求
CImPduClientDBQueryResponse|数据库查询响应
CImPduClientRemoveSessionRequest|
CImPduClientRemoveSessionResponse|
CImPduClientServiceSetting|服务设置
CImPduClientDepartmentRequest|部门信息请求
CImPduClientDepartmentResponse|部门信息响应

##imconn.h/cpp
###类CImConn
继承自CRefObject（util.cpp）  
该类维持着所有的C/S的连接。静态方法`FindImConn`以net_handle_t类型（int）的句柄（handle）为参数，返回具体的连接对象。

待续
