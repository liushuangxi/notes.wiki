## 8.1 Web服务器设计中的关键约束
1. 性能
   * 网络性能
   * 单次请求的延迟性
   * 网络效率
2. 可伸缩性
3. 简单性
4. 可修改性
   * 可进化性
   * 可扩展性
   * 可定制性
   * 可配置性
   * 可重用性
5. 可见性
6. 可移植性
7. 可靠性
## 8.2 Nginx的架构设计
### 8.2.1 优秀的模块化设计
1. 高度抽象的模块接口
2. 模块接口非常简单，具有很高的灵活性
3. 配置模块的设计
4. 核心模块接口的简单化
5. 多层次多类别的模块模块设计
### 8.2.2 事件驱动架构
### 8.2.3 请求的多阶段异步处理
#### 划分请求的阶段
1. 将阻塞进程的方法按照相关的触发事件分解为两个阶段
2. 将阻塞方法调用按照时间分解为多个阶段的方法调用
3. 在“无所事事”且必须等待系统响应，从而导致进程空转时，使用定时器划分阶段
4. 如果阻塞方法完全无法继续划分，则必须使用独立的进程执行这个阻塞方法
### 8.2.4 管理进程、多工作进程设计
#### 组成
* 1个master管理进程
* 多个相同的worker进程
* 1个可选的cache manager进程
* 1个可选的cache loader进程
#### 优点
* 利用多核系统的并发处理能力
* 负载均衡
* 管理进程会负责监控工作进程的状态，并负责监控其行为
### 8.2.5 平台无关的代码实现
### 8.2.6 内存池的设计
### 8.2.7 使用统一管道过滤器模式的HTTP过滤模块
## 8.3 Nginx框架中的核心结构体ngx_cycle_t
### 8.3.1 [ngx_listening_t结构体](https://github.com/nginx/nginx/blob/release-1.14.0/src/core/ngx_connection.h)
<pre>
struct ngx_listening_s {
    ngx_socket_t        fd;    //socket套接字句柄

    struct sockaddr    *sockaddr;    //监听sockaddr地址
    socklen_t           socklen;    //sockaddr地址长度
    size_t              addr_text_max_len;    //字符串形式存储IP地址的最大长度
    ngx_str_t           addr_text;    //字符串形式存储IP地址

    int                 type;

    int                 backlog;    //TCP实现监听时的backlog队列
    int                 rcvbuf;    //接收缓冲区大小
    int                 sndbuf;    //发送缓冲区大小
#if (NGX_HAVE_KEEPALIVE_TUNABLE)
    int                 keepidle;
    int                 keepintvl;
    int                 keepcnt;
#endif

    /* handler of accepted connection */
    ngx_connection_handler_pt   handler;    //新的TCP连接成功建立后的处理方法

    void               *servers;  /* array of ngx_http_in_addr_t, for example */

    ngx_log_t           log;
    ngx_log_t          *logp;

    size_t              pool_size;
    /* should be here because of the AcceptEx() preread */
    size_t              post_accept_buffer_size;
    /* should be here because of the deferred accept */
    ngx_msec_t          post_accept_timeout;

    ngx_listening_t    *previous;
    ngx_connection_t   *connection;

    ngx_uint_t          worker;

    unsigned            open:1;
    unsigned            remain:1;
    unsigned            ignore:1;

    unsigned            bound:1;       /* already bound */
    unsigned            inherited:1;   /* inherited from previous process */
    unsigned            nonblocking_accept:1;
    unsigned            listen:1;
    unsigned            nonblocking:1;
    unsigned            shared:1;    /* shared between threads or processes */
    unsigned            addr_ntop:1;
    unsigned            wildcard:1;

#if (NGX_HAVE_INET6)
    unsigned            ipv6only:1;
#endif
    unsigned            reuseport:1;
    unsigned            add_reuseport:1;
    unsigned            keepalive:2;

    unsigned            deferred_accept:1;
    unsigned            delete_deferred:1;
    unsigned            add_deferred:1;
#if (NGX_HAVE_DEFERRED_ACCEPT && defined SO_ACCEPTFILTER)
    char               *accept_filter;
#endif
#if (NGX_HAVE_SETFIB)
    int                 setfib;
#endif

#if (NGX_HAVE_TCP_FASTOPEN)
    int                 fastopen;
#endif

};
</pre>