## 3.1 链表和链表节点的实现
### 链表节点结构 [listNode](https://github.com/antirez/redis/blob/3.0.0/src/adlist.h#L35)
<pre>
typedef struct listNode {
    //前置节点
    struct listNode *prev;

    //后置节点
    struct listNode *prev;

    //节点的值
    void *value;
}listNode;
</pre>
### 链表结构 [list](https://github.com/antirez/redis/blob/3.0.0/src/adlist.h#L46)
<pre>
typedef struct list {
    //表头节点
    listNode *head;

    //表尾节点
    listNode *tail;

    //链表所包含的节点数量
    unsigned long len;

    //节点复制函数
    void *(*dup)(void *ptr);

    //节点释放函数
    void (*free)(void *ptr);

    //节点值对比函数
    int (*match)(void *ptr,void *key);
}list;
</pre>
### 特性
* 双端
* 无环
* 表头指针和表尾指针
* 链表长度计数器
* 多态

## 源码分析
### BRPOP、BLPOP [实现](https://redisbook.readthedocs.io/en/latest/datatype/list.html)
1. 阻塞调用
    1. [blockingPopGenericCommand](https://github.com/antirez/redis/blob/3.0.0/src/t_list.c#L1027)
    2. [blockForKeys](https://github.com/antirez/redis/blob/3.0.0/src/t_list.c#L774)
2. 解除阻塞
    1. [pushGenericCommand](https://github.com/antirez/redis/blob/3.0.0/src/t_list.c#L294)
    2. [dbAdd](https://github.com/antirez/redis/blob/3.0.0/src/db.c#L92)
    3. [signalListAsReady](https://github.com/antirez/redis/blob/3.0.0/src/t_list.c#L845)
    4. [processCommand](https://github.com/antirez/redis/blob/3.0.0/src/redis.c#L2125)
    5. [handleClientsBlockedOnLists](https://github.com/antirez/redis/blob/3.0.0/src/t_list.c#L947)