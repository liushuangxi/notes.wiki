## 应用场景
* 少量列表项 && (小整数值 || 较短字符串)
## 7.1 压缩列表的构成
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
### [添加元素](https://github.com/redis-io/redis/blob/3.0.0/src/ziplist.c#L577)