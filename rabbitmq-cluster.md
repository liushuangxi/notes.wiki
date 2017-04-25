## 集群
[RabbitMQ安装](https://github.com/liushuangxi/notes/wiki/rabbitmq)

### 设置 Erlang Cookie
<pre>
将主机上的.erlang.cookie复制到其他机器上(Erlang通信需要)

文件位置
$HOME/.erlang.cookie
/var/lib/rabbitmq/.erlang.cookie
</pre>

### 后台运行 RabbitMQ
<pre>
非主机上运行
需要在每台机器上设置集群节点的HOST

rabbitmqctl stop
rabbitmq-server -detached
</pre>

### 组建集群
<pre>
非主机上运行

nodeN # rabbitmqctl stop_app 
nodeN # rabbitmqctl join_cluster rabbit@node
nodeN # rabbitmqctl start_app
</pre>

### 设置镜像队列策略
<pre>
任意机器上运行(vhost:vhost名字)

rabbitmqctl -p vhost set_policy ha-all ".*" '{"ha-mode":"all"}'
</pre>

### 故障恢复
<pre>
正常节点：rabbit@up；故障节点：rabbit@down
摘除故障节点，以一个新的节点加入集群

rabbit@up机器上
./rabbitmqctl forget_cluster_node rabbit@down

rabbit@down机器上
cd 安装目录

rm -rf ./var/libs/rabbitmq/*

./rabbitmq-server -detached

./rabbitmqctl stop_app
./rabbitmqctl join_cluster_node rabbit@up
./rabbitmqctl start_up

</pre>

## HaProxy
### 安装
<pre>
apt-get install haproxy
</pre>

### 设置
* 配置文件
<pre>
/etc/haproxy/haproxy.cfg
</pre>
* 示例
<pre>
global
        log /dev/log    local1
        log /dev/log    local1 notice
        chroot /var/lib/haproxy
        user haproxy
        group haproxy
        daemon
listen rabbitmq host-01:8000
        mode tcp
        log global
        retries 3
        timeout connect 5s
        timeout client  5s
        timeout server  5s
        option tcplog
        option persist
        balance leastconn
        server rmq-01 host-01:5672 check
        server rmq-02 host-02:5672 check
</pre>
* 启动
<pre>
sudo haproxy -f /etc/haproxy/haproxy.cfg 
</pre>

### 使用
<pre>
使用/etc/haproxy/haproxy.cfg中配置的host-01:8000连接RabbitMQ，效果和host-01:5672一致
</pre>

### 问题
* [镜像队列故障恢复](http://www.360doc.com/content/15/0312/15/20874412_454584335.shtml)
* haproxy 超时时间设置，影响程序的连接时间
* [队列同步](https://github.com/liushuangxi/tools/blob/master/Queue/sync_queues.php)，否则会造成数据丢失
<pre>
rabbitmq sync_queue [-p &lt;vhost>] queue
</pre>