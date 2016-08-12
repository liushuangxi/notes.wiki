[官方教程](http://www.rabbitmq.com/download.html)    [使用说明](https://geewu.gitbooks.io/rabbitmq-quick/content/index.html)    [集群部署](http://www.jianshu.com/p/db0f5496f0d2)    [集群部署](https://github.com/liushuangxi/notes/wiki/rabbitmq-cluster/)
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

