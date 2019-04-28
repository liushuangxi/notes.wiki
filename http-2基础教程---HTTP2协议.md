## 5.1 HTTP/2分层
* 二进制协议
* 首部压缩
* 多路复用
* 加密传输
## 5.2 连接
是否支持h2
* 连接不加密，客户端利用Upgrade首部表明期望h2，服务器返回101 Switching Protocols响应
* 连接加密，客户端在ClientHello消息体中设置ALPN(应用层协议协商)扩展表明期望h2，服务器用同样方式回复
* HTTP Alternative Services

魔法字节流(connection preface)，作为连接的第一份数据
* h1，返回错误
* h2，会有一个SETTINGS帧紧随其后。服务器为了确认它可以支持h2，会声明收到客户端的SETTINGS帧，并返回一个它自己的SETTINGS帧(反过来也需要确认)，然后确认环境正常，可以开始使用h2

## 5.3 帧
HTTP/2是基于帧(frame)的协议。采用分帧是为了将重要信息都封装起来，让协议的解析方可以轻松阅读、解析并还原信息 相比之下，h1不是基于帧的，而是以文本分隔
帧类型
* DATA，传输流的核心内容
* HEADERS，包含HTTP首部，和可选的优先级参数
* PRIORITY，指示或者更改流的优先级和依赖
* RST_STREAM，允许一端停止流
* SETTINGS，协商连接级参数
* PUSH_PROMISE，提示客户端，服务器要推送些东西
* PING，测试连接可用性和往返时延
* GOAWAY，告诉另一端，当前端已结束
* WINDOW_UPDATE，协商一端将要接收多少字节(用于流量控制)
* CONTINUATION，用以扩展 HEADER 数据块