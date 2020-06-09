## 使用场景
* 有序集合键
  * 使用跳跃表场景
    * 元素数量比较多
    * 元素成员(字符串)比较长
* 集群节点内部数据结构
## [详解](http://www.cnblogs.com/jiangz222/p/7117908.html)
## 5.1 跳跃表的实现
### 跳跃表节点结构 [redis.h](https://github.com/antirez/redis/blob/2.8.24/src/redis.h#L560)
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

### 跳跃表结构 [redis.h](https://github.com/antirez/redis/blob/2.8.24/src/redis.h#L570)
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
#### 1. 定位插入节点的位置，定位该位置前每层的最后一个节点Node
rank[level]: Node到开始节点的跨度<br>
update[level]: 指向Node的指针
#### 2. 设置插入节点的层高
rank[level]: 0（新增加的层高）<br>
update[level]: 指向开始节点，设置跨度为跳表长度（新增加的层高）
#### 3. 插入节点，设置当前节点和Node的forward对应关系
当前节点的跨度 = Node当前层跨度 - (rank[0] - rank[level])
Node节点的跨度 = rank[0] - rank[level] + 1
#### 