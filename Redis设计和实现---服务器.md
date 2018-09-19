## 14.1 命令请求的执行过程
### 14.1.1 发送命令请求
* 客户端将命令请求转换成协议格式，然后通过套接字发送给服务器
### 14.1.2 读取命令请求
1. 读取套接字中协议格式的命令请求，将其保存到客户端状态的输入缓冲区
2. 对输入缓冲区中的命令请求进行分析，将参数和参数个数保存到客户端状态的argv属性和argc属性中
3. 调用命令执行器，执行指定命令
### 14.1.3 命令执行器（1）：查找命令实现
1. 根据argv[0]参数，在命令表中查找指定命令
2. 将找到的命令保存到客户端状态的cmd属性里边
#### redisCommand结构
| 属性 | 类型 | 作用 |
| ------------- |:-------------:| -----:|
| name | char * | 名字 |
| proc | redisCommandProc * | 函数指针，指向命令的实现函数 |
| arity | int | 命令参数的个数 |
| sflags | char * | 字符串形式的标识值 |
| flags | int | 二进制形式的标识值 |
| calls | long long | 总执行次数 |
| milliseconds| long long | 总执行时间 |
#### sflags属性的标识
| 标识 | 意义 | 示例 |
| ------------- |:-------------:| -----:|
| w | 写入 | SET\RPUSH\DEL |
| r | 只读 | GET\STRLEN\EXISTS |
| m | 检查内存 | SET\APPEND\RPUSH\LPUSH\SADD |
| a | 管理 | SAVE\BGSAVE\SHUTDOWN |
| P | 发布订阅 | PUBLISH\SUBSCRIBE\PUBSUB |
| s | Lua中使用 |  |
| R | 随机命令 | SPOP\SRANDMEMBER\SSCAN\RANDOMEKEY |
| S | 排序 | SINTER\SUNION\SDIFF\SMEMBER |
| l | 载入数据使用 | INFO\SHUTDOWN |
| t | 过期数据相关 | SLAVEOF\PING |
| M | 监视器相关 | EXEC |
### 14.1.4 命令执行器（2）：执行预备操作
* 客户端cmd指针是否指向null
* 参数个数
* 身份认证
* 内存占用
### 14.1.5 命令执行器（3）：调用命令的实现函数
### 14.1.6 命令执行器（4）：执行后续工作
* 记录慢日志
* 更新redisCommand milliseconds/calls属性
* 写入AOF缓冲区
* 传播给从服务器
### 14.1.7 将命令回复给客户端
### 14.1.8 客户端接收并打印命令回复
## 14.2 serverCron函数
### redisServer结构
<pre>
struct redisServer{
    //当前时间(秒)
    time_t unixtime;

    //当前时间(毫秒)
    long long mstime;

    //默认每10秒更新一次的时钟缓存
    //用于计算键的空转时长
    unsigned lruclock:22;

    //已使用内存峰值
    size_t stat_peak_memery;
};
</pre>
### 14.2.1 更新服务器时间缓存
### 14.2.2 更新LRU时钟
### 14.2.3 更新服务器每秒执行命令次数
### 14.2.4 更新服务器内存峰值记录
### 14.2.5 处理SIGTERM信号
### 14.2.6 管理客户端资源
### 14.2.7 管理数据库资源
### 14.2.8 执行被延迟的BGREWRITEAOF
### 14.2.9 检查持久化操作的运行状态
### 14.2.10 将AOF缓冲区中的内容写入AOF文件
### 14.2.11 关闭异步客户端
### 14.2.12 增加cronloops计数器的值
## 14.3 初始化服务器
### 14.3.1 初始化服务器状态结构
* 设置运行ID
* 设置默认运行频率
* 设置默认配置文件路径
* 设置运行架构
* 设置默认端口号
* 设置默认RDB/AOF持久化条件
* 初始化LRU时钟
* 创建命令表
### 14.3.2 载入配置选项
* 终端输入
* 配置文件读取
### 14.3.3 初始化服务器数据结构
#### 数据结构
* server.clients链表
* server.db数组
* server.pubsub_channels/server.pubsub_patterns
* server.lua
* server.slowlog
#### 设置
* 设置进程处理信号
* 创建共享对象
* 打开监听端口
* 为serverCron创建时间事件
* 打开AOF文件
* 初始化I/O模块
### 14.3.4 还原数据库状态
### 14.3.5 执行事件循环