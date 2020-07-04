## 使用场景
* 有序集合键
  * 使用跳跃表场景
    * 元素数量比较多
    * 元素成员(字符串)比较长
* 集群节点内部数据结构
## [详解](http://www.cnblogs.com/jiangz222/p/7117908.html)
## 5.1 跳跃表的实现
### 跳跃表节点结构 [zskiplistNode](https://github.com/antirez/redis/blob/3.0.0/src/redis.h#L560)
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

### 跳跃表结构 [zskiplist](https://github.com/antirez/redis/blob/3.0.0/src/redis.h#L570)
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

## 源码分析
### 节点插入过程 [zslInsert](https://github.com/antirez/redis/blob/3.0.0/src/t_zset.c#L109)
<pre>
zskiplistNode *zslInsert(zskiplist *zsl, double score, robj *obj) {
    //指向插入位置前每层最后一个节点的指针
    zskiplistNode *update[ZSKIPLIST_MAXLEVEL], *x;
    //插入位置前每层最后一个节点到开始节点的距离
    unsigned int rank[ZSKIPLIST_MAXLEVEL];
    int i, level;

    redisAssert(!isnan(score));
    x = zsl->header;
    for (i = zsl->level-1; i >= 0; i--) {
        /* store rank that is crossed to reach the insert position */
        rank[i] = i == (zsl->level-1) ? 0 : rank[i+1];
        while (x->level[i].forward &&
            (x->level[i].forward->score < score ||
                (x->level[i].forward->score == score &&
                compareStringObjects(x->level[i].forward->obj,obj) < 0))) {

            //计算每层最后一个节点到开始节点的距离
            rank[i] += x->level[i].span;
            x = x->level[i].forward;
        }

        //指向每层最后一个节点的指针
        update[i] = x;
    }
    /* we assume the key is not already inside, since we allow duplicated
     * scores, and the re-insertion of score and redis object should never
     * happen since the caller of zslInsert() should test in the hash table
     * if the element is already inside or not. */
    level = zslRandomLevel();

    //插入节点层高大于当前最大层高
    if (level > zsl->level) {
        for (i = zsl->level; i < level; i++) {
            rank[i] = 0;
            update[i] = zsl->header;
            update[i]->level[i].span = zsl->length;
        }
        zsl->level = level;
    }

    x = zslCreateNode(level,score,obj);

    for (i = 0; i < level; i++) {
        //设置插入节点和每层前一个节点的向前指针
        x->level[i].forward = update[i]->level[i].forward;
        update[i]->level[i].forward = x;

        /* update span covered by update[i] as x is inserted here */
        //插入节点跨度 = 每层最后一个节点的向前跨度 - (最底层节点到开始节点的距离 - 当前层节点到开始节点的距离)
        x->level[i].span = update[i]->level[i].span - (rank[0] - rank[i]);

        //每层最后一个节点的向前跨度 = 最底层节点到开始节点的距离 - 当前层节点到开始节点的距离
        update[i]->level[i].span = (rank[0] - rank[i]) + 1;
    }

    /* increment span for untouched levels */
    //插入层高小于当前最大层高的时候，需要将该跨度内节点的跨度+1
    for (i = level; i < zsl->level; i++) {
        update[i]->level[i].span++;
    }

    x->backward = (update[0] == zsl->header) ? NULL : update[0];
    if (x->level[0].forward)
        x->level[0].forward->backward = x;
    else
        zsl->tail = x;

    zsl->length++;
    return x;
}
</pre>