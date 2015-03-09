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