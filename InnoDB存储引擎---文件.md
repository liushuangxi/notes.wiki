## 3.1 参数文件
文件位置查找

<pre>
mysql --help | grep my.cnf
</pre>
找不到配置文件的时候，会以编译时指定的默认值和源代码中指定的默认值为准
### 3.1.1 什么是参数
### 3.1.2 参数类型
* 动态参数（实例生命周期中可以修改）
  * 全局级别（global）
  * 会话级别（session）
* 静态参数（实例生命周期中不可修改）

动态参数修改命令
<pre>
SET
| [global | session] system_var_name = expr
| [@@global. | @@session. | @@] system_var_name = expr
</pre>
## 3.2 日志文件
### 3.2.1 错误日志（error log）
参数
* log_error（文件位置）
### 3.2.2 慢查询日志（slow query log）
参数
* log_slow_queries（是否开启慢查询）
* log_queries_not_using_indexes（没有用到索引的查询）
* log_output（慢日志输出的位置）
  * FILE（默认）
  * TABLE（mysql.slow_log）
* slow_query_type
  * 0：不记录
  * 1：根据运行时间
  * 2：根据逻辑IO次数
  * 3：根据运行时间和逻辑IO次数
* long_query_time（慢查询时间）
* long_query_io（逻辑IO次数）
### 3.2.3 二进制日志（binlog）
记录了对MySQL数据库执行更改的所有操作（包括空操作，不包括SELECT和SHOW这类操作）

作用
* 恢复
* 复制
* 审计

参数
* datadir（文件路径）
* log-bin（文件名称）
* max_binlog_size（单个二进制文件的最大值；默认1G）
* binlog_cache_size（存储未提交的二进制日志；基于会话，默认32K）
  * binlog_cache_use
  * binlog_cache_disk_use
* sync_binlog（每写缓冲多少次就同步磁盘；默认0）
* binlog-do-db（同步那些DB）
* binlog-ignore-db（排除那些DB）
* log-slave-update（将master的binlog写入自己的binlog；默认OFF）
* binlog_format（二进制日志的格式；默认：STATEMENT）
  * STATEMENT（逻辑SQL语句）
  * ROW（数据行更改）
  * MIXED（混合使用STATEMENT和ROW；默认使用STATEMENT）
### 3.2.4 查询日志（log）
## 3.3 套接字文件
参数
* socket（文件位置）
## 3.4 pid文件
参数
* pid_file（文件位置）
## 3.5 表结构定义文件
\.frm文件
## 3.6 InnoDB存储引擎文件
### 3.6.1 表空间文件
存储的数据按表空间进行存放

参数
* innodb_data_file_path（表空间文件路径）
* innodb_file_per_table（独立表空间）
  * 命名：表名.ibd
  * 存储：数据、索引、Insert Buffer BitMap；其他信息存放在默认的表空间中
### 3.6.2 重做日志文件
日志文件组中每个重做日志文件的大小一致，并以循环写入的方式运行

<img alt='日志文件组' width='500px' src='https://github.com/liushuangxi/resource/blob/master/images/2020/m3g4WRnm7hkuISSZk0CIkQODxVOesulK.png'>

重做日志写入过程

<img alt='重做日志写入过程' width='500px' src='https://github.com/liushuangxi/resource/blob/master/images/2020/CoSi5vJGJT4tbchfEgvborovkw1G8oZ6.png'>

参数
* innodb_log_file_size（重做日志文件的大小）
  * 设置过大：恢复时间可能较长
  * 设置过小：1.一个事务的日志需要多次切换重做日志文件；2.频繁地发生async checkpoint，导致性能的抖动
* innodb_log_files_in_group（日志文件组中重做日志文件的数量，默认：2）
* innodb_mirrored_log_groups（日志镜像文件组的数量，默认：1）
* innodb_log_group_home_dir（日志文件组所在路径）

重做日志和二进制日志区别
 对比 | 重做日志 | 二进制日志  
-|-|-
 范围 | 存储引擎本身的事务日志 | 所有与数据库有关的日志记录
 内容 | 页更改的物理情况 | 事务的逻辑日志
 写入 | 随时 | 事务提交前进行提交

重做日志结构
 字段 | 说明
-|-
redo_log_type | 日志类型，1B
space | 表空间ID，4B(压缩存储)
page_no | 页偏移量
redo_log_body | 数据部分