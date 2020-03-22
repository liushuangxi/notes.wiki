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
2. 写密集的情况下宕机，数据恢复可能需要很长的时间
#### Change Buffer
对一条记录进行UPDATE，分为两个过程
1. 将记录标记为已删除
2. 真正将记录删除

配置项
* innodb_change_buffering
  * inserts,deletes,purges,changes,all,none
* innodb_change_buffer_max_size
  * 默认：25（1/4缓冲池空间）
#### Insert Buffer的内部实现

### 两次写（Double Writer）
### 自适应哈希索引（Adaptive Hash Index）
### 异步IO（Async IO）
### 刷新邻接页（Flush Neighbor Page）