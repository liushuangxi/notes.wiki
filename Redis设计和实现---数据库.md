## 9.1 服务器中的数据库
### 服务器状态 [server.h/redisServer](https://github.com/antirez/redis/blob/5.0/src/server.h)
<pre>
struct redisServer {
    //一个数组，保存着服务器中的所有数据库
    redisDB *db;

    //服务器的数据库数量
    int dbnum;
};
</pre>
## 9.2 切换数据库
### 切换命令
<pre>
SELECT N
</pre>
### 客户端状态 [server.h/client](https://github.com/antirez/redis/blob/5.0/src/server.h)
<pre>
typedef struct redisClient {
    //记录客户端当前正在使用的数据库
    redisDb *db;
}redisClient;
</pre>