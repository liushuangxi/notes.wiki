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

名称 | 大小（字节） | 说明 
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
FILE_PAGE_INDEX | 0x45BF | B+树叶节点
FILE_PAGE_ALLOCATED | 0x0000 | 该页为最新分配
FILE_PAGE_UNDO_LOG  | 0x0002 | Undo Log 页
FILE_PAGE_INODE | 0x0003 | 索引节点
FILE_PAGE_IBUF_FREE_LIST | 0x0004 | Insert Buffer 空闲列表
FILE_PAGE_BITMAP | 0x0005 | Insert Buffer 位图
FILE_PAGE_SYS | 0x0006 | 系统页
FILE_PAGE_TRX_SYS | 0x0007 | 事务系统数据
FILE_PAGE_FSP_HDR | 0x0008 | File Space Header
FILE_PAGE_XDES | 0x0009 | 扩展描述页
FILE_PAGE_BLOB | 0x000A | BLOB页

### 4.4.2 Page Header
记录数据页的状态信息，共56字节

名称 | 大小（字节） | 说明 
-|-|-
PAGE_N_DIR_SLOTS | 2 | Page Directory（页目录）中的Slot（槽）数
PAGE_HEAP_TOP | 2 | 堆中第一个记录的指针
PAGE_N_HEAP | 2 | 堆中的记录数
PAGE_FREE | 2 | 指向可重用空间的首指针
PAGE_GARBAGE | 2 | 已删除记录的字节数
PAGE_LAST_INSERT | 2 | 最后插入记录的位置
PAGE_DIRECTION | 2 | 最后插入的方向 <br> * PAGE_LEFT（0x01） <br> * PAGE_RIGHT（0x02）<br> * PAGE_SAME_REC（0x03）<br> * PAGE_SAME_PAGE（0x04）<br> * PAGE_NO_DIRECTION（0x05）
PAGE_N_DIRECTION | 2 | 一个方向连续插入记录的数量
PAGE_N_RECS | 2 | 该页中记录的数量
PAGE_MAX_TRX_ID | 8 | 当前页的最大事务ID
PAGE_LEVEL | 2 | 当前页在索引中的位置
PAGE_INDEX_ID | 8 | 当前页属于那个索引
PAGE_BTR_SEG_LEAF | 10 | 叶子节点段头页地址
PAGE_BTR_SEG_TOP | 10 | 非叶节点段头页地址

### 4.4.3 Infimum 和 Supermum Record
两个虚拟的行记录
* 限定记录的边界
* 页创建时被建立
* 任何情况下不会被删除

### 4.4.4 User Record 和 Free Space

### 4.4.5 Page Directory
> 存放了记录的相对位置（存放的是页相对位置，而不是偏移量）

> InnoDB存储引擎的槽是一个稀疏目录，一个槽中可能包含多个记录，当记录被插入或删除时需要对槽进行分裂或平衡的维护操作

### 4.5.6 File Trailer
FIL_PAGE_END_LSN（8字节）
* 前4字节，该页的checksum
* 后4字节，与File Header中的FIL_PAGE_LSN相同

### 4.5.7 InnoDB 数据页结构示例分析