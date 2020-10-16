## 4.1 索引组织表
主键选择
1. 非空的唯一索引
   * 第一个定义的非空唯一索引（不是建表时列的顺序）
2. 自动创建一个6字节大小的指针
## 4.2 InnoDB逻辑存储结构
> 所有数据都被逻辑的存放在一个表空间中，表空间由段、区、页（块）组成。

<img alt='InnoDB逻辑存储结构' width='500px' 
src="https://raw.githubusercontent.com/liushuangxi/resource/master/images/2020/IQ6rDHwoM64AhDBrqHHFDltZAZ6NaaUO.png">
<br>
<br>
<img width='1000px' src="https://img-blog.csdn.net/20180718113322315?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2JvaHU4Mw==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70">
<br>
<br>
<img width='1000px' src="https://img-blog.csdn.net/20140902191746906?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvendsZWFnbGU=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center">
<br>
### 4.2.1 表空间
存储内容
* 每张表的表空间
   * 数据、索引、Insert Buffer Bitmap页
* 共享表空间
   * 回滚信息、插入缓冲索引页、系统事务信息、二次写缓冲

### 4.2.2 段
> 常见的段有数据段、索引段、回滚段等

### 4.2.3 区
> 区是由连续页组成的空间，在任何情况下每个区的大小都为1MB。为了保证区中页的连续性，InnoDB存储引擎一次从磁盘申请4-5个区

> 在启用了参数innodb_file_per_table后，创建的表默认大小是96K
在每个段开始时，先用32个页大小的碎片页来存放数据，在使用完这些页之后才是64个连续页的申请；目的是：对于一些小表，或者是undo这类的段，可以在开始时申请较少的空间，节省磁盘容量的开销

参数
* innodb_page_size（默认页的大小）
   * 4K、8K、16K

### 4.2.4 页
页类型
* 数据页（B-tree Node）
* undo页（undo Log Page）
* 系统页（System Page）
* 事务数据页（Transaction system Page）
* 插入缓冲位图页（Insert Buffer Bitmap）
* 插入缓冲空闲列表页（Insert Buffer Free List）
* 未压缩的二进制大对象页（Uncompressed BLOB Page）
* 压缩的二进制大对象页（compressed BLOB Page）

### 4.2.5 行
每个页可存储行数
* 最小：2
* 最大：7992；16KB / 2 - 200，[设置](https://github.com/mysql/mysql-server/blob/5.7/storage/innobase/include/btr0btr.h#L49)

## [4.3 InnoDB行记录格式](https://github.com/liushuangxi/notes/wiki/InnoDB存储引擎---InnoDB行记录格式)
## [4.4 InnoDB数据页结构](https://github.com/liushuangxi/notes/wiki/InnoDB存储引擎---InnoDB数据页结构)
## 4.5 Named File Formats机制
## [4.6 约束](https://github.com/liushuangxi/notes/wiki/InnoDB存储引擎---约束)
## [4.7 视图](https://github.com/liushuangxi/notes/wiki/InnoDB存储引擎---视图)
## [4.8 分区表](https://github.com/liushuangxi/notes/wiki/InnoDB存储引擎---分区表)