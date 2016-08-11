[官方教程](http://www.rabbitmq.com/download.html)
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
* 新增一个用户
<pre>
rabbitmqctl  add_user  Username  Password
</pre>
* 删除一个用户
<pre>
rabbitmqctl  delete_user  Username
</pre>
* 修改用户的密码
<pre>
rabbitmqctl  change_password  Username  Newpassword
</pre>
* 查看当前用户列表
<pre>
rabbitmqctl  list_users 
</pre>

##用户角色##
* 超级管理员(administrator)
* 监控者(monitoring)
* 策略制定者(policymaker) 
* 普通管理者(management) 
* 其他
* 设置用户角色
<pre>
rabbitmqctl  set_user_tags  User  Tag 
</pre>