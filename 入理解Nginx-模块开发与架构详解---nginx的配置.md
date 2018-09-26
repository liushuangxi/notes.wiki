## 2.1 运行中的Nginx进程间的关系
* 单进程
* 多进程(master-worker)
  * master
    * 提供管理服务
  * worker
    * 提高健壮性
    * 多核利用率
## 2.2 Nginx配置的通用语法
### 2.2.1 块配置项
块配置项由一个块配置项名和一对大括号组成
### 2.2.2 配置项的语法格式
配置项名 配置项值1 配置项值2 ... ;
### 2.2.3 配置项的注释
\#
### 2.2.4 配置项的单位
* 空间大小
  * K\k, KB
  * M\m, MB
* 时间
  * ms, 毫秒
  * s, 秒
  * m, 分钟
  * h, 小时
  * d, 天
  * w, 周
  * M, 月
  * y, 年
### 2.2.5 在配置中使用变量
## 2.3 Nginx服务的基本配置
### 2.3.1 用于调试进程和定位问题的配置项
* 守护进程
  * daemon on | off
* master/worker工作方式
  * master_process on | off
* error日志
  * error_log /path/file level;
* 特殊的调试点
  * debug_points [ stop | abort ]
* 指定客户端输出debug级别日志
  * debug_connection [ IP | CIDR ]
* coredump大小
  * worker_rlimit_core size;
* coredump目录
  * working_directory path;
### 2.3.2 正常运行的配置项
* 定义环境变量
  * env VAR|VAR=VALUE
* 嵌入其他配置文件
  * include /path/file;
* pid文件的路径
  * pid path/file;
* 用户和用户组
  * user username [groupname];
* 句柄描述符个数
  * worker_rlimit_nofile limit;
* 限制信号队列
  * worker_rlimit_sigpending limit;