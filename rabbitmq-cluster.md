##集群##
[RabbitMQ安装](https://github.com/liushuangxi/notes/wiki/rabbitmq)

[集群介绍](https://www.rabbitmq.com/clustering.html)

###设置 Erlang Cookie###
<pre>
将主机上的.erlang.cookie复制到其他机器上(Erlang通信需要)

文件位置
$HOME/.erlang.cookie
/var/lib/rabbitmq/.erlang.cookie
</pre>

###后台运行 RabbitMQ###
<pre>
所有机器上运行

rabbitmqctl stop
rabbitmq-server -detached
</pre>

###组建集群###
<pre>
非主机上运行

nodeN # rabbitmqctl stop_app 
nodeN # rabbitmqctl join_cluster rabbit@node
nodeN # rabbitmqctl start_app
</pre>

###设置镜像队列策略###
<pre>
任意机器上运行
rabbitmqctl set_policy ha-all "^" '{"ha-mode":"all"}'
</pre>

##HAPROXY##
###安装###
<pre>
apt-get install haproxy
</pre>

###设置###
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
        contimeout      5000
        clitimeout      5000
        srvtimeout      5000
        option tcplog
        option persist
        balance leastconn
        server rmq-01 host-01:5672 check
        server rmq-02 host-02:5672 check
</pre>
* 检查文件
<pre>
sudo haproxy -f /etc/haproxy/haproxy.cfg 
</pre>
* 重启
<pre>
service haproxy restart
</pre>

###使用###
<pre>
使用/etc/haproxy/haproxy.cfg中配置的host-01:8000连接RabbitMQ，效果和host-01:5672一致
</pre>