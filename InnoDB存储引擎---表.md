## 4.1 索引组织表
主键选择
1. 非空的唯一索引
   * 第一个定义的非空唯一索引（不是建表时列的顺序）
2. 自动创建一个6字节大小的指针
## 4.2 InnoDB逻辑存储结构
所有数据都被逻辑的存放在一个表空间中，表空间由段、区、页（块）组成。

<img alt='InnoDB逻辑存储结构' width='500px' 
src="https://raw.githubusercontent.com/liushuangxi/resource/master/images/2020/IQ6rDHwoM64AhDBrqHHFDltZAZ6NaaUO.png">

### 4.2.1 表空间
存储内容
* 每张表的表空间
   * 数据、索引、Insert Buffer Bitmap页
* 共享表空间
   * 回滚信息、插入缓冲索引页、系统事务信息、二次写缓冲