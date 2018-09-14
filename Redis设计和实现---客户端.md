## 13.1 客户端属性
### 客户端结构 [server.h/client](https://github.com/antirez/redis/blob/5.0/src/server.h)
<pre>
typedef struct redisClient{
    //套接字描述符
    int fd;

    //名字
    robj *name;

    //标志
    int flags;

    //输入缓冲区
    sds querybuf;

    //命令与参数
    robj **argv   

    //命令个数
    int argc;

    //命令索引
    struct redisCommand *cmd;

    //身份认证
    int authenticated;

    //创建时间
    time_t ctime;
    
    //最后交互时间
    time_t lastinteraction;

    time_t obuf_soft_limit_reached_time;
}redisClient;
</pre>
### 13.1.1 套接字描述符
* -1，伪客户端
* \> -1，普通客户端
#### 列出普通客户端
<pre>
CLIENT list
</pre>
### 13.1.2 名字
#### 设置客户端名字
<pre>
CLIENT setname
</pre>
### 13.1.3 标志
#### 客户端角色
* REDIS_MASTER
* REDIS_SLAVE
* REDIS_PRE_PSYNC
* REDIS_LUA_CLIENT
#### 客户端状态
* REDIS_MONITOR
* REDIS_UNIX_SOCKET
* REDIS_BLOCKED
* REDIS_UNBLOCKED
* REDIS_MULTI
* REDIS_DIRTY_CAS
* REDIS_DIRTY_EXEC
* REDIS_CLOSE_ASAP
* REDIS_CLOSE_AFTER_REPLY
* REDIS_ASKING
* REDIS_FORCE_AOF
* REDIS_FORCE_REPL
### 13.1.4 输入缓冲区
* size < 1GB
### 13.1.5 命令与命令参数
### 13.1.6 命令的实现函数
### 13.1.7 输出缓冲区
#### 固定大小
REDIS_REPLY_CHUNK_BYTES 16KB
<pre>
typedef struct redisClient{
    char buf[REDIS_REPLY_CHUNK_BYTES];

    int bufpos;
}redisClient;
</pre>
#### 可变大小
<pre>
typedef struct redisClient{
    list *reply;
}redisClient;
</pre>
### 13.1.8 身份认证
### 13.1.9 时间
## 13.2 客户端的创建与关闭
### 13.2.1 创建普通客户端
### 13.2.2 关闭普通客户端
### 13.2.3 Lua脚本的伪客户端
#### 生命周期
在Redis服务器的整个生命周期中存在
### 13.2.4 AOF文件的伪客户端
#### 生命周期
载入AOF文件的过程中