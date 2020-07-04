## 4.1 字典的实现
### 哈希表节点结构 [dictEntry](https://github.com/antirez/redis/blob/3.0.0/src/dict.h#L46)
<pre>
typedef struct dictEntry {
    void *key;
    
    union {
        void *val;
        uint64_tu64;
        int64_ts64;
    } v;

    //指向下个哈希表节点，形成链表（解决哈希冲突）
    struct dictEntry *next;
}dictEntry;
</pre>

### 哈希表结构 [dictht](https://github.com/antirez/redis/blob/3.0.0/src/dict.h#L68)
<pre>
typedef struct dictht {
    //哈希表数组
    dictEntry **table;

    //哈希表大小
    unsigned long size;

    //哈希表大小掩码，用于计算索引值
    //总是等于size-1
    unsigned long sizemask;
 
    //该哈希表已有节点的数量
    unsinged long used;
}dictht;
</pre>

### 字典结构 [dict](https://github.com/antirez/redis/blob/3.0.0/src/dict.h#L75)
<pre>
typedef struct dict {
    //类型特定函数
    dictType *type;

    //私有数据
    void *privdata;

    //哈希表
    dictht ht[2];

    //rehash索引
    //当rehash不在进行时，值为-1
    int rehashidx;
}dict;
</pre>

## 4.2 哈希算法
* Murmurhash，随机分布，速度快

## 4.3 解决健冲突
* 新加节点添加到链表表头位置

## 4.4 rehash
### 步骤
1. 为字典ht[1]哈希表分配空间
    * 扩展，第一个大于ht[0].used*2 2的n次方
    * 收缩，第一个大于ht[0].used   2的n次方
2. 将ht[0]中所有健值对rehash到ht[1]
3. 释放ht[0]，将ht[1]设置为ht[0]，ht[1]新建空白哈希表
### 哈希表的扩展和收缩
<pre>
# 负载因子   = 哈希表已保存节点数量 / 哈希表大小
load_factor = ht[0].used / ht[0].size
</pre>
#### 触发条件
* NO BGSAVE/BGREWRITEAOF && load_factor >= 1
*    BGSAVE/BGREWRITEAOF && load_factor >= 5

## 4.5 渐进式rehash
### 步骤
1. 为ht[1]分配空间
2. rehashidx = 0
3. rehash ht[0][rehashidx] 到 ht[1]，++rehashidx
4. 完成，rehashidx = -1
### 渐进式rehas执行期间的哈希表操作
* 查找 ht[0] => ht[1]
* 新增 ht[1]

## 源码分析
### [字典讲解](https://redisbook.readthedocs.io/en/latest/internal-datastruct/dict.html)
### 扩容
1. [hsetCommand](https://github.com/redis-io/redis/blob/3.0.0/src/t_hash.c#L463)
2. [hashTypeSet](https://github.com/redis-io/redis/blob/3.0.0/src/t_hash.c#L169)
3. [dictReplace](https://github.com/redis-io/redis/blob/3.0.0/src/dict.c#L374)
4. [dictAdd](https://github.com/redis-io/redis/blob/3.0.0/src/dict.c#L322)
5. [dictAddRaw](https://github.com/redis-io/redis/blob/3.0.0/src/dict.c#L345)
   1. [_dictRehashStep](https://github.com/redis-io/redis/blob/3.0.0/src/dict.c#L316)
   2. [dictRehash](https://github.com/redis-io/redis/blob/3.0.0/src/dict.c#L244)
       * 渐进式 rehash
6. [_dictKeyIndex](https://github.com/redis-io/redis/blob/3.0.0/src/dict.c#L962)
7. [_dictExpandIfNeeded](https://github.com/redis-io/redis/blob/3.0.0/src/dict.c#L922)
8. [dictExpand](https://github.com/redis-io/redis/blob/3.0.0/src/dict.c#L203)
### 缩容
1. [hdelCommand](https://github.com/redis-io/redis/blob/3.0.0/src/t_hash.c#L651)
2. [hashTypeDelete](https://github.com/redis-io/redis/blob/3.0.0/src/t_hash.c#L223)
3. [htNeedsResize](https://github.com/redis-io/redis/blob/3.0.0/src/redis.c#L650)
### SCAN [参考](http://chenzhenianqing.com/articles/1101.html)
1. [scanGenericCommand](https://github.com/redis-io/redis/blob/3.0.0/src/db.c#L422)
2. [dictScan](https://github.com/redis-io/redis/blob/3.0.0/src/dict.c#L848)