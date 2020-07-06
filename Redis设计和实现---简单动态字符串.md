## 2.1 SDS的定义
### 结构 [sdshdr](https://github.com/antirez/redis/blob/3.0.0/src/sds.h#L40)
<pre>
struct sdshdr {
    //记录buf数组中已使用字节的数量
    //等于SDS所保存字符串的长度
    int len;

    //记录buf数组中未使用字节的数量
    int free;

    //字节数组，用于保存字符串
    char buf[];
}
</pre>

## 2.2 [SDS与C字符串的区别](http://redisbook.com/preview/sds/different_between_sds_and_c_string.html)
### 常数复杂度获取字符串长度
* O(1)
### 杜绝缓冲区溢出
### 减少修改字符串时带来的内存重分配次数
* C语言，每次修改都要进行内存重分配
* SDS优化策略
  1. 空间预分配
      * len < 1M，free=len
      * len >= 1M，free=1M
  2. 惰性空间释放
### 二进制安全
* buf[]=二进制数据
### 兼容部分C字符串函数

## 源码分析
### 编码设置 [tryObjectEncoding](https://github.com/antirez/redis/blob/3.0.0/src/object.c#L363)

1. 检查是否可以表示为整型
   * 字符串长度小于等于21
     * **21 = 20 + 1 (要判断的整数存储格式为字符串，所以末尾有\0)**
     * C LLONG_MAX（有符合数） 取值范围 0 ~ 9223372036854775807（19位）
     * C ULLONG_MAX（无符合数） 取值范围 0 ~ 18446744073709551615（20位）
   * 检查是否可以使用共享整型内存
2. 检查是否可以使用EMBSTR
   * **字符长度小于等于 REDIS_ENCODING_EMBSTR_SIZE_LIMIT（39）**
   * [redisObject](https://github.com/antirez/redis/blob/3.0.0/src/redis.h#L411) 长度为 16B
   * [sdshdr](https://github.com/antirez/redis/blob/3.0.0/src/sds.h#L40) 最小长度为 8 + 1 (\0) = 9B
   * jemalloc 可分配长度为 8、16、32、64 等字节的内存
   * EMBSTR 可选长度为
      * 32  - redisObject - sdshdr = 7
      * 64  - redisObject - sdshdr = 39
      * 128 - redisObject - sdshdr = 103
      * 综合考虑，选择了39，字符串不能太短、也不能太长
3. 检查剩余空间
   * **free > len / 10，则将剩余空间释放**
### 追加操作
1. [appendCommand](https://github.com/antirez/redis/blob/3.0.0/src/t_string.c#L418)
2. [sdscatlen](https://github.com/antirez/redis/blob/3.0.0/src/sds.c#L238)
3. [sdsMakeRoomFor](https://github.com/antirez/redis/blob/3.0.0/src/sds.c#L128)
   * 空间扩容，增加预留空间