## 1.1 nginx是什么
## 1.2 为什么选择nginx
* 更快
  * 正常情况, 单次请求会得到更快的响应
  * 高峰情况, nginx比其他web服务器更快的响应请求
* 高扩展性
* 高可靠性
* 低内存消耗
  * 10000个非活跃的HTTP keep-Alive连接在nginx消耗2.5M内存
* 单机支持10万以上的并发连接
* 热部署
* 最自由的BSD许可协议
## 1.3 准备工作
### 1.3.1 Linux操作系统
### 1.3.2 使用Nginx的必备软件
* GCC编译器
* PCRE库
* zlib库
* OpenSSL库
### 1.3.3 磁盘目录
* 源代码存放目录
* 编译阶段产生的中间文件的存放目录
* 部署目录
* 日志文件存放目录
### 1.3.4 Linux内核参数的优化
/etc/sysctl.conf

* fs.file-max
* net.ipv4.tcp_tw_reuse
* net.ipv4.tcp_keepalive_time
* net.ipv4.tcp_fin_timeout
* net.ipv4.tcp_max_tw_buckets
* net.ipv4.ip_local_port_range
* net.ipv4.tcp_rmem
* net.ipv4.tcp_wmem
* net.core.netdev_max_backlog
* net.core.rmem_default
* net.core.wmem_default
* net.core.rmem_max
* net.core.wmem_max
* net.ipv4.tcp_synccookies
* net.ipv4.tcp_max_syn_backlog
### 1.3.5 获取Nginx源码
## 1.4 编译安装Nginx
## 1.5 configure详解
### 1.5.1 configure的命令参数
* 路径相关参数
* 编译相关参数
* 依赖软件的相关参数
* 模块相关的参数
  * 事件模块
  * HTTP模块(默认编译)
  * HTTP模块(默认不会编译)
  * mail模块
  * 其他模块
### 1.5.2 configure执行流程
### 1.5.3 configure生成的文件
## 1.6 Nginx的命令行控制
* 指定配置文件
<pre>
nginx -c nginx.conf
</pre>
* 指定安装目录
<pre>
nginx -p /usr/local/nginx
</pre>
* 测试配置信息
<pre>
nginx -t
</pre>
* 快速停止
<pre>
nginx -s stop
</pre>
* 优雅停止
<pre>
nginx -s quit
* 重读配置
<pre>
nginx -s reload
</pre>
* 日志回滚
<pre>
nginx -s reopen
</pre>
</pre>