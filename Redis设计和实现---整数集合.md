## 6.1 整数集合的实现
### 整数集合结构 [intset.h/intset])(https://github.com/antirez/redis/blob/5.0/src/intset.h)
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