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

`当内外层块中的配置发生冲突时，究竟是以内层块还是外层块的配置为准，取决于解析这个配置项的模块`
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
  * daemon on|off
* master/worker工作方式
  * master_process on|off
* error日志
  * error_log /path/file level;
* 特殊的调试点
  * debug_points [stop|abort]
* 指定客户端输出debug级别日志
  * debug_connection [IP|CIDR]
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
### 2.3.3 优化性能的配置项
* 进程个数
  * worker_processes numbers;
* 绑定进程到内核
  * worker_cpu_affinity cpumask [cpumask ...]
* SSL硬件加速
  * ssl_engine device;
* 进程优先级
  * worker_priority nice;
### 2.3.4 事件类配置项
* accept锁
  * accept_mutex [on|off]
* lock文件
  * lock_file path/file;
* 延迟时间
  * accept_mutex_delay Nms;
* 批量建立新连接
  * multi_accept [on|off]
* 选择事件模型
  * use [kqueue|rtsig|epoll|/dev/poll|select|poll|eventport];
* 最大连接数
  * worker_connections numbers;
## 2.4 用http核心模块配置一个静态web服务器
### 2.4.1 虚拟主机与请求的分发
* 监听端口
  * listen address:port [default_server|[backlog=num|rcvbuf=size|sndbuf=size|accept_filter=filter|deferred|bind|ssl]];
* 主机名称
  * server_name name [...];
  * 匹配优先级
    * 完全匹配
    * 后缀匹配
    * 前缀匹配
    * 正则匹配
* server_names_hash_bucket_size
  * server_names_hash_bucket_size size;
* server_names_hash_max_size
  * server_names_hash_max_size size;
* 重定向主机名称的处理
  * server_name_in_redirect on|off;
* location
  * location [=|~|~*|^~|@] /uri/ {...}
  * =, 完全匹配
  * ~, 大小写敏感
  * ~*, 大小写不敏感
  * ^~, 前缀匹配
  * @, 内部重定向
### 2.4.2 文件路径的定义
* root
  * root path;
* alias
  * alias path;
* index
  * index file ...;
* error_page
  * error_page code [code ...] [=|=answer-code] uri | @named_location
* 递归使用error_page
  * recursive_error_page [on|off]
* try_files
  * try_files path1 [path2] uri;
### 2.4.3 内存及磁盘资源的配置
* 存储HTTP头部的内存buffer大小
  * client_header_buffer_size size(1k);
* 存储超大HTTP头部的内存buffer大小
  * large_client_header_buffers number(4) size(8k);
* HTTP包体只存储到磁盘文件中
  * client_body_in_file_only on|clean|off;
* HTTP包体尽量写入到一个内存buffer中
  * client_body_in_single_buffer on|off;
* 存储HTTP包体的内存buffer大小
  * client_body_buffer_size size(8k/16k);
* HTTP包体的临时存放目录
  * client_body_temp_path dir-path [level1[level2[level3]]]
* connection_pool_size
  * connection_pool_size size(256);
* request_pool_size
  * request_pool_size size(4k);
### 2.4.4 网络连接的设置
* 读取HTTP头部的超时时间
  * client_header_timeout time(60s);
* 读取HTTP包体的超时时间
  * client_body_timeout time(60s);
* 发送响应的超时时间
  * sent_timeout time(60s);
* reset_timeout_connection
  * reset_timeout_connection on|off;
* lingering_close
  * lingering_close off|on|always
* lingering_time
  * lingering_time time(30s);
* lingering_timeout
  * lingering_time time(5s);
* keepalive_disable
  * keepalive_disable [msie6|safari|none];
* keepalive_timeout
  * keepalive_timeout time(75s);
* keepalive_request
  * keepalive_request n(100);
* tcp_nodelay
  * tcp_nodelay on|off;
* tcp_nopush
  * tcp_nopush on|off;
### 2.4.5 MIME类型的设置
* MIME type与文件扩展的映射 
<pre>
types {
    text/html html;
    text/html conf;
    image/gif gif;
    image/jpg jpg;
}
</pre>
* 默认MIME type
  * default_type MIME-type(text/plain);
* types_hash_bucket_size
  * types_hash_bucket_size size(32|64|128);
* types_hash_max_size
  * types_hash_max_size size(1024);
### 2.4.6 对客户端请求的限制
* 按HTTP方法名限制用户请求
  * limit_except method ... {...};
* HTTP请求包体的最大值
  * client_max_body_size size(1m);
* 对请求的限速
  * limit_rate speed(0);
* limit_rate_after
  * limit_rate_after time(1m);
### 2.4.7 文件操作的优化
* sendfile系统调用
  * sendfile on|off;
* AIO系统调用
  * aio on|off;
* directio
  * directio on|off;
* directio_alignment
  * directio_alignment size(512b);
* 打开文件缓存
  * open_file_cache max=N [inactive=time] | off
* 是否缓存打开文件错误的信息
  * open_file_cache_errors on|off;
* 不被淘汰的最小访问次数
  * open_file_cache_min_uses number(1);
* 检查缓存中元素有效性的频率
  * open_file_cache_valid time(60s);
### 2.4.8 对客户端请求的特殊处理
* 忽略不合法的HTTP头部
  * ignore_invalid_headers on|off;
* HTTP头部是否允许下划线
  * underscores_in_headers on|off;
* 对If-Modified-Since头部的处理策略
  * if_modified_since [off|exact|before];
* 文件未找到时是否记录到error日志
  * log_not_found on|off;
* merge_slashes
  * merge_slashes on|off;
* DNS解析地址
  * resolver address ...;
* DNS解析的超时时间
  * resolver_timeout time(30s);
* 返回错误页面时是否在Server中注明Nginx版本
  * server_tokens on|off;
* [ngx_http_core_module模块提供的变量](http://nginx.org/en/docs/http/ngx_http_core_module.html#variables)
## 2.5 用HTTP proxy module配置一个反向代理服务器
### 2.5.1 负载均衡的基本配置
* upstream块
  * upstream name {...}
* server块
  * server name [weight=number|max_fails=number|fail_timeout=time|down|backup]
* ip_hash
  * ip_hash;
### 2.5.2 反向代理的基本配置
* proxy_pass
  * proxy_pass URL;
* proxy_method
  * proxy_method method;
* proxy_hide_header
  * proxy_hide_header the_header;
* proxy_pass_header
  * proxy_pass_header the_header;
* proxy_pass_request_body
  * proxy_pass_request_body on|off;
* proxy_pass_request_headers
  * proxy_pass_request_headers
* proxy_redirect
  * proxy_redirect [default|off|redirect replacement]
* proxy_next_upstream
  * proxy_next_upstream [error|timeout|invalid_header|http_500|http_502|http_503|http_504|http_404|off]