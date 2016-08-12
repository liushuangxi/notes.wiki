##集群##
###设置 Erlang Cookie###
<pre>
需在不同机器上设置相同的 Erlang Cookie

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
node2 # rabbitmqctl stop_app 
node2 # rabbitmqctl join_cluster rabbit@node1
node2 # rabbitmqctl start_app
</pre>

###设置镜像队列策略###
<pre>
rabbitmqctl set_policy ha-all "^" '{"ha-mode":"all"}'
</pre>

###检查集群状态###
<pre>
rabbitmqctl cluster_status
</pre>