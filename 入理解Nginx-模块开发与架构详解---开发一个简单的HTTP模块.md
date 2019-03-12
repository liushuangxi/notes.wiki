## 3.1 如何调用http模块
1. worker进程主循环
   * 调用事件模块
2. 事件模块
   * 建立TCP连接
   * 根据配置文件交由HTTP框架处理
3. HTTP框架
   * 接收请求的HTTP包头
   * 根据location配置调用HTTP模块处理请求
4. HTTP模块(N)
   * 处理请求
   * 发送HTTP响应时依次调用所有HTTP过滤模块
5. HTTP过滤模块链表
   * 根据配置文件决定如何处理
   * 所有HTTP过滤模块返回
6. HTTP模块(N)
   * 处理后返回
7. HTTP框架
   * 控制权交还
8. 事件模块
   * 控制权交还
## 3.2 准备工作
### 3.2.1 [整形的封装](https://github.com/nginx/nginx/blob/release-1.14.0/src/core/ngx_config.h)
<pre>
typedef intptr_t        ngx_int_t;
typedef uintptr_t       ngx_uint_t;
typedef intptr_t        ngx_flag_t;
</pre>
### 3.2.2 [ngx_str_t数据结构](https://github.com/nginx/nginx/blob/release-1.14.0/src/core/ngx_string.h)
<pre>
typedef struct {
    size_t      len;
    u_char     *data;
} ngx_str_t;
</pre>
### 3.2.3 [ngx_list_t数据结构](https://github.com/nginx/nginx/blob/release-1.14.0/src/core/ngx_list.h)
<pre>
typedef struct ngx_list_part_s  ngx_list_part_t;

struct ngx_list_part_s {
    void             *elts;     //指向数组的起始地址
    ngx_uint_t        nelts;    //数组中已经使用了多少元素
    ngx_list_part_t  *next;     //下一个链表元素ngx_list_part_t的地址
};

typedef struct {
    ngx_list_part_t  *last;     //指向链表的最后一个数组元素
    ngx_list_part_t   part;     //链表的首个元素数组
    size_t            size;     //单个元素存储大小
    ngx_uint_t        nalloc;   //ngx_list_part_t数组的容量
    ngx_pool_t       *pool;     //内存池对象
} ngx_list_t;
</pre>
### 3.2.4 [ngx_table_elt_t数据结构](https://github.com/nginx/nginx/blob/release-1.14.0/src/core/ngx_hash.h)
<pre>
typedef struct {
    ngx_uint_t        hash;
    ngx_str_t         key;
    ngx_str_t         value;
    u_char           *lowcase_key;
} ngx_table_elt_t;
</pre>
### 3.2.5 [ngx_buf_t数据结构](https://github.com/nginx/nginx/blob/release-1.14.0/src/core/ngx_buf.h)
<pre>
typedef struct ngx_buf_s  ngx_buf_t;

struct ngx_buf_s {
    u_char          *pos;
    u_char          *last;
    off_t            file_pos;
    off_t            file_last;

    u_char          *start;         /* start of buffer */
    u_char          *end;           /* end of buffer */
    ngx_buf_tag_t    tag;
    ngx_file_t      *file;
    ngx_buf_t       *shadow;


    /* the buf's content could be changed */
    unsigned         temporary:1;

    /*
     * the buf's content is in a memory cache or in a read only memory
     * and must not be changed
     */
    unsigned         memory:1;

    /* the buf's content is mmap()ed and must not be changed */
    unsigned         mmap:1;

    unsigned         recycled:1;
    unsigned         in_file:1;
    unsigned         flush:1;
    unsigned         sync:1;
    unsigned         last_buf:1;
    unsigned         last_in_chain:1;

    unsigned         last_shadow:1;
    unsigned         temp_file:1;

    /* STUB */ int   num;
};
</pre>
### 3.2.6 [ngx_chain_t数据结构](https://github.com/nginx/nginx/blob/release-1.14.0/src/core/ngx_buf.h)
<pre>
struct ngx_chain_s {
    ngx_buf_t    *buf;
    ngx_chain_t  *next;
};
</pre>
## 3.3 如何将自己的HTTP模块编译进Nginx
### 3.3.1 config文件的写法
* ngx_addon_name, 模块名称
* HTTP_MODULES, 所有的HTTP模块名称
* NGX_ADDON_SRCS, 新增模块源代码目录
### 3.3.2 利用configure脚本将定制的模块加入到Nginx中
### 3.3.3 直接修改Makefile文件
## 3.4 HTTP模块的数据结构
   * [ngx_module_s](https://github.com/nginx/nginx/blob/release-1.14.0/src/core/ngx_module.h)
<pre>
struct ngx_module_s {
    ngx_uint_t            ctx_index;
    ngx_uint_t            index;

    char                 *name;

    ngx_uint_t            spare0;
    ngx_uint_t            spare1;

    ngx_uint_t            version;
    const char           *signature;

    void                 *ctx;
    ngx_command_t        *commands;
    ngx_uint_t            type;

    ngx_int_t           (*init_master)(ngx_log_t *log);

    ngx_int_t           (*init_module)(ngx_cycle_t *cycle);

    ngx_int_t           (*init_process)(ngx_cycle_t *cycle);
    ngx_int_t           (*init_thread)(ngx_cycle_t *cycle);
    void                (*exit_thread)(ngx_cycle_t *cycle);
    void                (*exit_process)(ngx_cycle_t *cycle);

    void                (*exit_master)(ngx_cycle_t *cycle);

    uintptr_t             spare_hook0;
    uintptr_t             spare_hook1;
    uintptr_t             spare_hook2;
    uintptr_t             spare_hook3;
    uintptr_t             spare_hook4;
    uintptr_t             spare_hook5;
    uintptr_t             spare_hook6;
    uintptr_t             spare_hook7;
};
</pre>
   * [ngx_http_module_t](https://github.com/nginx/nginx/blob/release-1.14.0/src/http/ngx_http_config.h)
<pre>
typedef struct {
    ngx_int_t   (*preconfiguration)(ngx_conf_t *cf);
    ngx_int_t   (*postconfiguration)(ngx_conf_t *cf);

    void       *(*create_main_conf)(ngx_conf_t *cf);
    char       *(*init_main_conf)(ngx_conf_t *cf, void *conf);

    void       *(*create_srv_conf)(ngx_conf_t *cf);
    char       *(*merge_srv_conf)(ngx_conf_t *cf, void *prev, void *conf);

    void       *(*create_loc_conf)(ngx_conf_t *cf);
    char       *(*merge_loc_conf)(ngx_conf_t *cf, void *prev, void *conf);
} ngx_http_module_t;
</pre>
   * [ngx_command_s](https://github.com/nginx/nginx/blob/release-1.14.0/src/core/ngx_conf_file.h)
<pre>
struct ngx_command_s {
    ngx_str_t             name;
    ngx_uint_t            type;
    char               *(*set)(ngx_conf_t *cf, ngx_command_t *cmd, void *conf);
    ngx_uint_t            conf;
    ngx_uint_t            offset;
    void                 *post;
};
</pre>
## 3.5 定义自己的HTTP模块
   * [ngx_http_core_module](https://github.com/nginx/nginx/blob/release-1.14.0/src/http/ngx_http_core_module.h)
<pre>
typedef enum {
    NGX_HTTP_POST_READ_PHASE = 0,

    NGX_HTTP_SERVER_REWRITE_PHASE,

    NGX_HTTP_FIND_CONFIG_PHASE,
    NGX_HTTP_REWRITE_PHASE,
    NGX_HTTP_POST_REWRITE_PHASE,

    NGX_HTTP_PREACCESS_PHASE,

    NGX_HTTP_ACCESS_PHASE,
    NGX_HTTP_POST_ACCESS_PHASE,

    NGX_HTTP_PRECONTENT_PHASE,

    NGX_HTTP_CONTENT_PHASE,

    NGX_HTTP_LOG_PHASE
} ngx_http_phases;
</pre>