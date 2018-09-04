## 3.1 链表和链表节点的实现
### 链表节点结构 [adlist.h/listNode](https://github.com/antirez/redis/blob/unstable/src/adlist.h)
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
### 链表结构 [adlist.h/list]((https://github.com/antirez/redis/blob/unstable/src/adlist.h))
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