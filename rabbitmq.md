[官方教程](http://www.rabbitmq.com/download.html)    [使用说明](https://geewu.gitbooks.io/rabbitmq-quick/content/index.html)    [集群部署](http://www.jianshu.com/p/db0f5496f0d2)
##apt-get##
###安装###
<pre>
echo 'deb http://www.rabbitmq.com/debian/ testing main' | sudo tee /etc/apt/sources.list.d/rabbitmq.list
sudo apt-get update
sudo apt-get install rabbitmq-server
</pre>

###启动###
<pre>
service rabbitmq-server start
</pre>

##用户管理##
* [使用说明](http://www.rabbitmq.com/man/rabbitmqctl.1.man.html)
* 新增用户
<pre>
rabbitmqctl add_user \<username> \<password>
</pre>
* 删除用户
<pre>
rabbitmqctl delete_user \<username>
</pre>
* 修改用户密码
<pre>
rabbitmqctl change_password \<username> \<newpassword>
</pre>
* 查看用户列表
<pre>
rabbitmqctl list_users
</pre>

##用户角色##
* [使用说明](http://www.rabbitmq.com/man/rabbitmqctl.1.man.html)
* 超级管理员(administrator)
* 监控者(monitoring)
* 策略制定者(policymaker) 
* 普通管理者(management) 
* 其他
* 设置用户角色
<pre>
rabbitmqctl set_user_tags \<username> \<tag> ...
</pre>

##VHOST设置##
* [使用说明](http://www.rabbitmq.com/man/rabbitmqctl.1.man.html)
* 新增vhost
<pre>
rabbitmqctl add_vhost \<vhost>
</pre>
* 删除vhost
<pre>
rabbitmqctl delete_vhost \<vhost>
</pre>
* 查看vhost列表
<pre>
rabbitmqctl list_vhosts [\<vhostinfoitem> ...]
</pre>
* 设置用户权限
<pre>
rabbitmqctl set_permissions [-p \<vhost>] \<user> \<conf> \<write> \<read>
</pre>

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