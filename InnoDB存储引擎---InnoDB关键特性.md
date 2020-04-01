### 插入缓冲（Insert Buffer）
#### Insert Buffer
    对于非聚集索引的插入或更新操作，不是每一次直接插入到索引页中，而是先判断插入的非聚集索引页是否在缓冲池中，若在，则直接插入，若不在，则先放入到一个Insert Buffer对象中。然后再以一定的频率和情况进行Insert Buffer和辅助索引页子节点的merge（合并）操作，这时通常能将多个插入合并到一个操作中，大大提高了对于非聚集索引插入的性能。

使用条件
1. 索引是辅助索引（secondary index）
2. 索引不是唯一（unique）的

负面影响
1. 写密集的情况下，插入缓冲会占用过多的缓冲池内存
    * 默认：1/2缓冲池空间
    * 参数：IBUF_POOL_SIZE_PER_MAX_SIZE
2. 写密集的情况下数据库宕机，数据库恢复可能需要很长的时间
#### Change Buffer
对一条记录进行UPDATE，分为两个过程
1. 将记录标记为已删除
2. 真正将记录删除

配置项
* innodb_change_buffering
  * inserts、deletes、purges、changes、all、none
* innodb_change_buffer_max_size
  * 默认：25（1/4缓冲池空间）
#### Insert Buffer的内部实现
数据结构：B+树

存储位置：共享表空间（ibdata1）

非叶子节点
名称 | 空间 | 描述  
-|-|-
space | 4B | 表空间ID
marker | 1B | 标记：兼容老版本
offset | 4B | 页所在的偏移量

叶子节点
名称 | 空间 | 描述  
-|-|-
space | 4B | 表空间ID
marker | 1B | 标记：兼容老版本
offset | 4B | 页所在的偏移量
metadata | 4B | 元信息

#### Insert Buffer Bitmap
标记每个辅助索引页的可用空间；每个Bitmap页追踪16384个辅助索引页（256个区）

数据结构
名称 | 大小 | 说明 
-|-|-
IBUF_BITMAP_FREE | 2b | 辅助索引页可用空间数量<br>0：无<br>1：剩余空间>1/32<br>2：剩余空间>1/16<br>3：剩余空间>1/8
IBUF_BITMAP_BUFFERED | 1b | 1：有记录被缓存在Insert Buffer B+树中
IBUF_BITMAP_IBUF | 1b | 1：该页为Insert Buffer B+树的索引页
#### Merge Insert Buffer
* 辅助索引页被读取到缓冲池时
* Insert Buffer Bitmap页追踪到该辅助索引页已无可用空间时
* Master Thread
### 两次写（Double Writer）
架构

<img alt='InnoDB存储引擎doublewriter架构' width='500px' src='https://github.com/liushuangxi/resource/blob/master/images/2020/LhFprlrqgRGgTxu0N5tLvdj1a8ZFvpCw.png'>

组成
* 内存中的doublewrite buffer，2MB
* 物理磁盘上共享表空间中连续的128个页（2个区），2MB

过程
1. 通过memcpy函数将脏页复制到内存中的doublewrite buffer
2. 通过doublewrite buffer再分两次，每次1MB顺序的写入共享表空间的物理磁盘上，然后马上调用fsync函数，同步磁盘，避免缓冲写带来的问题
3. 完成doublewrite页的写入后，再将doublewrite buffer中的页写入各个表空间文件中，此时的写入是离散的
### 自适应哈希索引（Adaptive Hash Index）
要求
1. 以同样的模式访问了100次
2. 页通过该模式访问了N次，N=页中的记录*1/16

特点
* 只能用来搜索等值的查询
### 异步IO（Async IO）
优势
* IO请求异步处理
* 可以进行IO Merge操作

参数
* innodb_use_native_aio
### 刷新邻接页（Flush Neighbor Page）
当刷新一个脏页时，检测该页所在区的所有页，如果是脏页，那么一起进行刷新。通过AIO可以将多个IO写入操作合并为一个IO操作

参数
* innodb_flush_neighbors
