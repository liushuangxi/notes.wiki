## 使用场景
* 有序集合键
  * 使用跳跃表场景
    * 元素数量比较多
    * 元素成员(字符串)比较长
* 集群节点内部数据结构
## [详解](http://www.cnblogs.com/jiangz222/p/7117908.html)
## 5.1 跳跃表的实现
### 跳跃表节点结构 [server.h/zskiplistNode](https://github.com/antirez/redis/blob/2.8.24/src/redis.h#L560)
<pre>
typedef struct zskiplistNode {
    //层
    struct zskiplistLevel{
        //前进指针
        struct zskiplistNode *forward;

        //跨度
        unsigned int span;
    }level[];

    //后退指针
    struct zskiplistNode *backward;
    
    //分值
    double score;

    //成员对象
    robj *obj;
}zskiplistNode;
</pre>

### 跳跃表结构 [server.h/zskiplist](https://github.com/antirez/redis/blob/2.8.24/src/redis.h#L570)
<pre>
typedef struct zskiplist {
    //表头节点和表尾节点
    struct zskiplistNode *header, *tail;

    //表中节点的数量
    unsigned long length;

    //表中层数最大的节点的层数
    int level;
}zskiplist;
</pre>

### 节点插入过程 [t_zset.c](https://github.com/antirez/redis/blob/2.8.24/src/t_zset.c#L109)
