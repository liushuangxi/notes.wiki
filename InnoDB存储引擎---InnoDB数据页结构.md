数据页组成
* File Header（文件头）
* Page Header（页头）
* Infimum（最小）和 Supermum（最大） Records
* User Records（用户记录，行记录）
* Free Space（空闲空间）
* Page Directory（页目录）
* File Trailer（文件结尾信息）

### 4.4.1 File Header
记录页的头信息，共38字节

名称 | 大小 | 说明 
-|-|-
FIL_PAGE_SPACE_OR_CHKSUM | 4 | 页的checksum值，4.0之前为0
FIL_PAGE_OFFSET | 4 | 页的偏移值
FIL_PAGE_PREV | 4 | 当前页的上一页
FIL_PAGE_NEXT | 4 | 当前页的下一页 
FIL_PAGE_LSN | 8 | 该页最后被修改的日志序列位置LSN
FIL_PAGE_TYPE | 2 | 页的类型
FIL_PAGE_FILE_FLUSH_LSN | 8 | 系统表空间：文件被更新到的LSN
FIL_PAGE_ARCH_LOG_NO_OR_SPACE_ID | 4 | 4.1开始，代表页属于那个表空间

页类型

名称 | 十六进制 | 解释 
-|-|-
FILE_PAGE_  |  |
FILE_PAGE_  |  |
FILE_PAGE_  |  |
FILE_PAGE_  |  |
FILE_PAGE_  |  |
FILE_PAGE_  |  |
FILE_PAGE_  |  |
FILE_PAGE_  |  |
