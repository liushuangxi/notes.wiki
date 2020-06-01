## 2.1 InnoDB存储引擎概述
## 2.2 InnoDB存储引擎的版本
<img alt='InnoDB各版本功能对比' width='800px' src='https://raw.githubusercontent.com/liushuangxi/resource/master/images/2020/yDFWwV5aUxWkPhYGxYZ4NucdN0kzdwlt.webp'>

## 2.3 [InnoDB体系结构](https://github.com/liushuangxi/notes/wiki/InnoDB存储引擎---InnoDB体系结构)

#### 3.重做日志缓冲
* innodb_log_buffer_size（default: 8MB）
* 刷新回磁盘策略
  * Master Thread 每隔一秒
  * 每个事务提交时
  * 剩余空间大小小于1/2
#### 4.额外的内存池
## 2.4 Checkpoint技术
### Write Ahead Log 策略
* 事务提交时，先写重做日志，再修改页
* 由于发生宕机而导致数据丢失时，通过重做日志来完成数据的恢复
* 事务ACID中D（Durability持久性）的要求
### 解决的问题
* 缩短数据库的恢复时间
* 缓冲池不够用时，将脏页刷新到磁盘
* 重做日志不可用时，刷新脏页
### 分类
* Sharp Checkpoint
* Fuzzy Checkpoint
### Fuzzy Checkpoint
* Master Thread Checkpoint
  * 每秒/每十秒的速度从缓冲池的脏页列表中刷新一定比例的页回磁盘
  * 异步处理
* FLUSH_LRU_LIST Checkpoint(LRU列表)
  * Page Cleaner 线程处理
  * innodb_lru_scan_depth（default:1024）
* Async/sync Flush Checkpoint(重做日志)
* Dirty Page too much Checkpoint
  * innodb_max_dirty_pages_pct（default:75）
## 2.5 Master Thread 工作方式
### 2.5.1 InnoDB 1.0.x 版本之前的 Master Thread
#### 主循环
##### 每1秒一次操作
* 重做日志缓冲刷新到磁盘，即使这个事务还没有提交（总是）
* 合并插入缓冲（可能）
* 至多刷新100个InnoDB的缓冲池中的脏页到磁盘（可能）
* 如果当前没有用户活动，则切换到后台循环（可能）
##### 每10秒一次操作
* 合并至多5个插入缓冲（总是）
* 重做日志缓冲刷新到磁盘（总是）
* 删除无用的undo页（总是）
* 刷新100个或者10个脏页到磁盘（总是）
#### 后台循环
* 删除无用的undo页（总是）
* 合并20个插入缓冲（总是）
* 跳回到主循环（总是）
* 不断刷新100个脏页直到符合条件（可能，跳转到刷新循环中完成）
#### 刷新循环
#### 暂停循环
### 2.5.2 InnoDB 1.2.x 版本之前的 Master Thread
#### innodb_io_capacity
* 合并插入缓冲：5% x innodb_io_capacity
* 刷新脏页：innodb_io_capacity
#### innodb_max_dirty_pages_pct
> 默认值修改：90 => 75
#### innodb_adaptive_flushing
> 在缓冲池脏页比例小于innodb_max_dirty_pages_pct时，与buf_flush_get_desired_flush_rate函数来判断需要刷新脏页最合适的数量。
通过判断生成重做日志的速度来决定最合适的刷新脏页数量
#### innodb_purge_batch_size
> 控制full purge回收的undo页的数量
### 2.5.3 InnoDB 1.2.x 版本的 Master Thread

## 2.6 [InnoDB关键特性](https://github.com/liushuangxi/notes/wiki/InnoDB存储引擎---InnoDB关键特性)

## 2.7 启动、关闭与恢复