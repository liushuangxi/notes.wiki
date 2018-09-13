## 10.1 RDB文件的创建和载入
* AOF开启，载入AOF文件
* AOF关闭，载入RDB文件
* RDB文件载入，服务器启动自动完成
### 10.1.1 SAVE命令执行时的服务器状态
* 阻塞请求
### 10.1.2 BGSAVE命令执行时的服务器状态
* 不阻塞请求
* SAVE、BGSAVE、BGREWRITEOF不能同时执行
### 10.1.3 RDB文件载入时的服务器状态
* 一直处于阻塞状态
## 10.2 自动间隔性保存
### 服务器状态 [server.h/redisServer](https://github.com/antirez/redis/blob/5.0/src/server.h)
<pre>
struct redisServer {
    //记录了保存条件的数组
    struct saveparam *saveparams;

    //修改计数器
    long long dirty;

    //上一次执行保存的时间
    time_t lastsave;
};

struct saveparam {
    //秒数
    time_t seconds;

    //修改数
    int changes;
}saveparam;
</pre>
### 10.2.1 设置保存条件
#### 默认条件
| 时间间隔 | 修改次数 |
| ----- |:----:| 
| 900 | 1 |
| 300 | 10 |
| 60 | 10000 |
### 10.2.2 dirty计数器和lastsave属性
### 10.2.3 检查保存条件是否满足
## 10.3 RDB文件结构
<pre>
REDIS | db_version | databases | EOF | check_sum
</pre>
### 10.3.1 databases部分
<pre>
SELECTDB | db_number | key_value_pairs
</pre>
### 10.3.2 key_value_pairs部分
<pre>
EXPIRETIME_MS | ms | TYPE | key | value
</pre>
### 10.3.3 values的编码
#### 字符串对象
* REDIS_ENCODING_INT
<pre>
ENCODING | integer
</pre>
* REDIS_ENCODING_RAW 

无压缩，len <= 20字节
<pre>
len | string
</pre>
有压缩，len > 20字节
<pre>
REDIS_RDB_ENC_LZF | compressed_len | origin_len | compressed_string
</pre>
#### 列表对象
* REDIS_ENCODING_LINKEDLIST
<pre>
list_length | item1 | ... | itemN
</pre>
#### 集合对象
* REDIS_ENCODING_HT
<pre>
set_size | elem1 | ... | elemN
</pre>
#### 哈希表对象
* REDIS_ENCODING_HT
<pre>
hash_size | key1 | value1 | ... | keyN | valueN
</pre>
#### 有序集合对象
* REDIS_ENCODING_SKIPLIST
<pre>
sorted_set_size | member1 | score1 | ... | memberN | scoreN
</pre>
#### INTSET编码的集合
#### ZIPLIST编码的列表、哈希表或者有序集合
## 10.4 分析RDB文件
