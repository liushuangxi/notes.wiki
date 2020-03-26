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
### 3.2.4 查询日志（log）
## 3.3 套接字文件
## 3.4 pid文件
## 3.5 表结构定义文件
## 3.6 InnoDB存储引擎文件