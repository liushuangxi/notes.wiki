##资料##
* [文件下载-官方](http://www.rabbitmq.com/download.html)    
* [命令介绍-官方](https://www.rabbitmq.com/manpages.html)
* [文档说明-官方](https://www.rabbitmq.com/documentation.html)
* [快速入门](https://geewu.gitbooks.io/rabbitmq-quick/content/index.html)
* [集群部署-参考](http://www.jianshu.com/p/db0f5496f0d2)
* [集群部署](https://github.com/liushuangxi/notes/wiki/rabbitmq-cluster/)

##安装##
###erlang###
<pre>
sudo apt-get install erlang erlang-doc
</pre>
###rabbitmq-server###
<pre>
echo 'deb http://www.rabbitmq.com/debian/ testing main' | sudo tee /etc/apt/sources.list.d/rabbitmq.list
sudo apt-get update
sudo apt-get install rabbitmq-server

service rabbitmq-server start
</pre>
###rabbitmq-management###
<pre>
rabbitmq-plugins enable rabbitmq_management

访问：http://server-name:15672/
说明：guest(默认账号)只能在本机(localhost)登陆, 远程登陆需使用新创建的账号。
</pre>

##用户管理##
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
* [角色说明](https://www.rabbitmq.com/management.html)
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

##集群设置##
* 开启应用
<pre>
rabbitmqctl start_app
</pre>
* 关闭应用
<pre>
rabbitmqctl stop_app
</pre>
* 加入集群
<pre>
rabbitmqctl join_cluster \<clusternode> [--ram]
注意:关闭应用后使用
</pre>
* 集群状态
<pre>
rabbitmqctl cluster_status
</pre>
* 设置集群名字
<pre>
rabbitmqctl set_cluster_name name
</pre>
* 修改节点名字
<pre>
rabbitmqctl rename_cluster_node oldnode1 newnode1 [oldnode2] [newnode2 ...]
</pre>