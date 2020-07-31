## 9.1 服务器中的数据库
### 服务器 [redisServer](https://github.com/redis-io/redis/blob/3.0.0/src/redis.h#L647)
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
### 客户端 [redisClient](https://github.com/redis-io/redis/blob/3.0.0/src/redis.h#L513)
<pre>
typedef struct redisClient {
    //记录客户端当前正在使用的数据库
    redisDb *db;
}redisClient;
</pre>
## 9.3 数据库键空间 [redisDb](https://github.com/redis/redis/blob/3.0.0/src/redis.h#L452)
<pre>
typedef struct redisDb {
    //数据库键空间，保存着数据库中的所有键值对
    dict *dict;
}redisDb;
</pre>
### 9.3.1 添加新键
### 9.3.2 删除键
### 9.3.3 更新键
### 9.3.4 对键取值
### 9.3.5 其他键空间操作
* FLUSHDB
* RAMDOMKEY
* DBSIZE
#### 读写键空间时的维护操作
* 键空间命中(hit)次数和未命中(miss)次数
* LRU(最后一次使用)时间
* 键过期，则删除键
* WATCH键，修改键时标记键为脏
* 键修改，服务器通知
## 9.4 设置键的生存时间或过期时间
### 9.4.1 设置过期时间
* EXPIRE
* PEXPIRE
* EXPIREAT
* PEXPIREAT
### 9.4.2 保存过期时间
<pre>
typedef struct redisDb {
    //过期字典，保存着键的过期时间
    dict *expires;
}redisDb;
</pre>
### 9.4.3 移除过期时间
<pre>
PERSIST
</pre>
### 9.4.4 计算并返回剩余生存时间
* TTL
* PTTL
### 9.4.5 过期键的判定
## 9.5 过期键删除策略
### 9.5.1 定时删除
* 内存友好，CPU不友好
### 9.5.2 惰性删除
* CPU友好，内存不友好
### 9.5.3 定期删除
## 9.6 Redis的过期键删除策略
### 9.6.1 惰性删除策略的实现
实现函数 [db.c/expireIfNeeded](https://github.com/redis-io/redis/blob/3.0.0/src/db.c#L821)
### 9.6.2 定期删除策略的实现
实现函数 [redis.c/activeExpireCycle](https://github.com/redis/redis/blob/3.0.0/src/redis.c#L755)
## 9.7 AOF、RDB和复制功能对过期键的处理
### 9.7.1 生成RDB文件
### 9.7.2 载入RDB文件
* 主服务器，载入未过期的键
* 从服务器，载入所有的键；数据同步的时候，数据库会被清空
### 9.7.3 AOF文件写入
### 9.7.4 AOF重写
### 9.7.5 复制
## 9.8 数据库通知
* 键空间通知
* 键事件通知
### 9.8.1 发送通知
### 9.8.2 发送通知的实现 [notifyKeyspaceEvent](https://github.com/redis/redis/blob/3.0.0/src/notify.c#L94)