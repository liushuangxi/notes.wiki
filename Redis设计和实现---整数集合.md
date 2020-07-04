## 6.1 整数集合的实现
### 整数集合结构 [intset.h](https://github.com/antirez/redis/blob/3.0.0/src/intset.h#L34)
<pre>
typedef struct intset {
    //编码方式
    uint32_t encoding;

    //集合包含的元素数量
    uint32_t length;

    //保存元素的数组
    int8_t contents[];
}
</pre>
encoding
* INTSET_ENC_INT16
* INTSET_ENC_INT32
* INTSET_ENC_INT64

contents[]
* 从小到大排列
* 不包含重复项
## 6.2 升级
### 好处
* 提升灵活性
* 节约内存
## 6.3 降级

## 源码分析
### [整数集合讲解](https://redisbook.readthedocs.io/en/latest/compress-datastruct/intset.html)
### 升级
1. [intsetAdd](https://github.com/redis-io/redis/blob/3.0.0/src/intset.c#L203)
2. [intsetUpgradeAndAdd](https://github.com/redis-io/redis/blob/3.0.0/src/intset.c#L156)
3. [intsetResize](https://github.com/redis-io/redis/blob/3.0.0/src/intset.c#L104)
### [SINTER](https://github.com/redis-io/redis/blob/3.0.0/src/t_set.c#L589)
1. 找出所有集合
2. 从小到大(集合长度)对集合进行排序
3. 遍历集合，找出交集元素
### [SUNION SDIFF](https://github.com/redis-io/redis/blob/3.0.0/src/t_set.c#L736)
1. 找出所有集合
2. 确定DIFF计算方法
   * 第一种
      1. 遍历第一个集合的所有元素
      2. 判断元素是否在其他集合中；如果没有在其他集合中并且遍历到了最后，则将元素添加到结果集合中
   * 第二种
      1. 遍历所有集合
      2. 遍历当前集合的所有元素
         * 如果当前集合是第一个集合，则将元素添加到结果集合
         * 如果当前集合非第一个集合，则将元素从结果集合中移除(存在，则移除；不存在，则空操作)