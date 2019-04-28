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
* h2，魔法字符串会有一个 SETTINGS 帧紧随其后。服务器为了确认它可以支持 h2，会声明收到客户端的 SETTINGS 帧，并返回一个它自己的 SETTINGS 帧(反过来也需要确认)， 然后确认环境正常，可以开始使用 h2