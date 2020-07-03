## 应用场景
* 少量列表项 && (小整数值 || 较短字符串)
## 7.1 压缩列表的构成 [结构](https://github.com/redis-io/redis/blob/3.0.0/src/ziplist.c#L141)
| 属性 | 类型 | 作用 |
| ------------- |:-------------:| -----:|
| zlbytes | uint32_t | 压缩列表占用内存字节数 |
| zltail | uint32_t | 表尾到起始地址字节数 |
| zllen | uint16_t | 节点数量 |
| entryX | 列表节点 |  |
| zlend | uint8_t | 压缩列表末端 |
## 7.2 压缩列表节点的构成 [zlentry](https://github.com/antirez/redis/blob/3.0.0/src/ziplist.c#L156)
| 属性 | 长度 | 作用 |
| ------------- |:-------------:| -----:|
| previous_entry_length | 1字节/5字节 | 前一节点的长度 |
| encoding/length |  | 节点类型和长度 |
| content |  | 节点的值 |
## 7.3 连锁更新

## 源码分析
### [压缩列表讲解](https://redisbook.readthedocs.io/en/latest/compress-datastruct/ziplist.html)
### [添加元素](https://github.com/redis-io/redis/blob/3.0.0/src/ziplist.c#L577) [参考](https://blog.csdn.net/u013139008/article/details/103131605)
1. 计算前置节点的长度 prevlen
2. 尝试对插入字符串进行编码，并且计算插入字符串的长度 reqlen
3. 计算新节点的长度
   * reqlen + 编码**前置结点长度**(prevlen)所需的字节数 + 编码**插入字符串长度**(reqlen)所需的字节数
4. 计算 previous_entry_length 长度变化 nextdiff
   * 编码新元素长度所需的字节数 - 编码前置节点长度所需的字节数
5. 重新分配内存
   * 重新设置元素插入位置
6. 向后移动插入位置元素及之后的元素到新位置
   * 留出空间给新元素
   * 更新 zltail 的位置
7. nextdiff 不为空时，触发连锁更新检查
8. 更新新节点信息