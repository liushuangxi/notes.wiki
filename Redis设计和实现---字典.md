## 4.1 字典的实现
### 哈希表节点结构 dictEntry
<pre>
typedef struct dictEntry {
    void *key;
    
    union {
        void *val;
        uint64_tu64;
        int64_ts64;
    } v;

    //指向下个哈希表节点，形成链表
    struct dictEntry *next;
}dictEntry;
</pre>
next属性:解决哈希冲突
### 哈希表结构 dict.h/dictht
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