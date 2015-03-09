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