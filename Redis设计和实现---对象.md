## 对象结构
<pre>
typedef struct redisObject {
    //类型
    unsigned type:4;

    //编码
   unsigned encoding:4;

    //指向底层实现数组的指针
    void *ptr;
}robj;
</pre>
## 8.1 对象的类型与编码
| 类型| 编码 | 对象 |
| ------------- |:-------------:| -----:|
|REDIS_STRING|REDIS_ENCODING_INT|整数|
|REDIS_STRING|REDIS_ENCODING_EMBSTR|embstr编码的简单动态字符串|
|REDIS_STRING|REDIS_ENCODING_RAW|简单动态字符串|
|REDIS_LIST|REDIS_ENCODING_ZIPLIST|压缩列表|
|REDIS_LIST|REDIS_ENCODING_LINKEDLIST|双端列表|
|REDIS_HASH|REDIS_ENCODING_ZIPLIST|压缩列表|
|REDIS_HASH|REDIS_ENCODING_HT|字典|
|REDIS_SET|REDIS_ENCODING_INTSET|整数集合|
|REDIS_SET|REDIS_ENCODING_HT|字典|
|REDIS_ZSET|REDIS_ENCODING_ZIPLIST|压缩列表|
|REDIS_ZSET|REDIS_ENCODING_SKIPLIST|跳表和字典|
## 8.2 字符串对象
### 保存方式
* int
  * 整数&&可以用long类型表示
* embstr
  * 字符串&&长度<=32字节
* raw
  * 字符串&&长度>32字节
### 注意
embstr对象只读，修改时embstr对象=>raw对象，保存为raw对象
## 8.3 列表对象
### 保存方式
* ziplist
  * 字符串长度<64字节&&元素数量<512个
  * list-max-ziplist-value, list-max-ziplist-entries
* linkedlist
  * 其他情况
## 8.4 哈希对象
### 保存方式
* ziplist
  * 键和值长度<64&&键值对数量<512
  * hash-max-ziplist-value, hash-max-ziplist-entries
* hashtable
  * 其他情况
## 8.5 集合对象
### 保存方式
* intset 
  * 整数&&数量<512
  * set-max-intset-entries
* hashtable
  * 其他情况
## 8.6 有序集合对象
zset结构
<pre>
typedef struct zset{
    zskiplist *zsl;
  
    dict *dict;
}zset;
</pre>
### 保存方式
* ziplist
  * 数量<128&&长度<64
  * zset-max-ziplist-value, zset-max-ziplist-entries
* skiplist
  * 其他情况
