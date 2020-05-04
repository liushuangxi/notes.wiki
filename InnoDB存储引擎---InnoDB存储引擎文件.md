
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