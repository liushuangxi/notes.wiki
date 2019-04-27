## 1.1 HTTP/0.9和HTTP/1.0
## HTTP/0.9
只有一个GET方法，没有首部，设计目标是为获取文本
## HTTP/1.0
* 首部
* 响应码
* 重定向
* 错误
* 条件请求
* 内容编码（压缩）
* 更多的请求方法

缺陷
* 多个请求不能共用一个连接
* 缺少强制的Host首部
* 缓存的选择相当丑陋
## 1.2 HTTP/1.1
* 缓存相关首部的扩展
* OPTIONS方法
* Upgrade首部
* Range（范围）请求
* 压缩和传输编码（transfer-encoding）
* 管道化（pipelining）
## 1.3 1.1版本之后
## 1.4 SPDY
## 1.5 HTTP/2
使用SPDY作为HTTP/2.0的起点

目标
* 延迟有明显改善
* 解决HTTP[队头阻塞](https://segmentfault.com/a/1190000013519925)问题
* 并行实现机制
* 保留HTTP/1.1的语义
* 明确定义HTTP/2.0和HTTP/1.x交互的方法
* 新的扩展点和策略