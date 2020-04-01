## 1.1 定义数据库和实例
定义
* 数据库：物理操作系统文件和其他形式文件类型的集合
* 实例：MySQL数据库由后台线程和一个共享内存区域组成

配置文件
* 配置文件目录：mysql --help | grep my.cnf
* 参数生效规则：以最后一个文件设置的为准

## 1.2 MySQL体系结构
<img alt='体系结构图' width='500px' src='https://raw.githubusercontent.com/liushuangxi/resource/master/images/2020/mWnu9PszgYx0h18ProPHgSVzqLM4G0b6.jpg'>

体系结构
* 连接池组件
* 管理服务和工具组件
* SQL接口组件
* 查询分析器组件
* 优化器组件
* 缓存（Cache）组件
* **插件式存储引擎**
  * 存储引擎是基于表的，而不是数据库
* 物理文件

## 1.3 MySQL存储引擎
### 1.3.1 InnoDB
* 支持事务
* 行锁设计
* 支持外键
* 支持非锁定一致性读
* 通过多版本并发控制（MVCC）获得高并发性
* 实现了SQL标准的4种隔离级别，默认为：REPEATABLE
* 使用next-key locking策略避免幻读现象
* 插入缓冲（Insert Buffer）
* 二次写（Double Write）
* 自适应哈希索引（Adaptive hash index）
* 预读（read ahead）
* 聚蔟索引
### 1.3.2 MyISAM
* 不支持事务
* 表锁设计
* 支持全文索引
* 缓冲池只缓冲索引文件，不缓冲数据文件
### 1.3.3 NDB
### 1.3.4 Memory
### 1.3.5 Archive
### 1.3.6 Federated
### 1.3.7 Maria
### 1.3.8 其他
## 1.4 各存储引擎之间的比较
[Storage Engines](https://dev.mysql.com/doc/refman/5.7/en/storage-engines.html)
## 1.5 连接MySQL
### 1.5.1 TCP/IP
### 1.5.2 命名管道和共享内存
### 1.5.3 UNIX域套接字