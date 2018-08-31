## 1.1 Mysql逻辑结构
* 第一层，连接处理、授权认证、安全等等
* 第二层，查询解析、分析、优化、缓存、内置函数、存储过程、视图、触发器等等
* 第三层，存储引擎
### 1.1.1 连接管理与安全性
### 1.1.2 优化与执行
## 1.2 并发控制
### 1.2.1 读写锁
### 1.2.2 锁粒度
* 表锁
* 行锁
## 1.3 事务
ACID
* 原子性 atomicity
* 一致性 consistency
* 隔离性 isolation
* 持久性 durablity
### 1.3.1 隔离级别
* READ UNCOMMITTED
* READ COMMITTED
* REPEATABLE READ
* SERIALIZABLE
### 1.3.2 死锁
解决方案
* 死锁检测
* 死锁超时
  * INNODB，将持有最少行级排他锁的事务回滚
### 1.3.3 事务日志