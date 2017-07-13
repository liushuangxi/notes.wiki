## 资料
* [安装](http://www.rabbitmq.com/download.html)    
* [文档](https://www.rabbitmq.com/documentation.html)
  * [Clustering ](https://www.rabbitmq.com/clustering.html)
  * [Highly Available](https://www.rabbitmq.com/ha.html)
  * [rabbitmqctl](https://www.rabbitmq.com/man/rabbitmqctl.1.man.html)
  * [Configuration](https://www.rabbitmq.com/configure.html)
  * [rabbitmq-env.conf](https://www.rabbitmq.com/man/rabbitmq-env.conf.5.man.html)
  * [Exchenage Type](https://www.rabbitmq.com/tutorials/tutorial-one-php.html)
  * [Time-To-Live Extensions](http://www.rabbitmq.com/ttl.html)
  * [Dead Letter Exchanges](http://www.rabbitmq.com/dlx.html)
* [集群部署](https://github.com/liushuangxi/notes/wiki/rabbitmq-cluster/)

## 安装 
### erlang [源码](https://pan.baidu.com/s/1skCaZTz)
<pre>
sudo apt-get install erlang erlang-doc
</pre>

### rabbitmq-server [源码](https://pan.baidu.com/s/1eRRVX4Y)
<pre>
echo 'deb http://www.rabbitmq.com/debian/ testing main' | sudo tee /etc/apt/sources.list.d/rabbitmq.list
sudo apt-get update
sudo apt-get install rabbitmq-server

service rabbitmq-server start
</pre>

### rabbitmq-management
<pre>
rabbitmq-plugins enable rabbitmq_management

访问：http://serverName:15672/
说明：guest(默认账号)只能在本机(localhost)登陆, 远程登陆需使用新创建的账号。
</pre>

### [rabbitmq_delayed_message_exchange](https://github.com/rabbitmq/rabbitmq-delayed-message-exchange)
* plugins目录：/usr/lib/rabbitmq/lib/rabbitmq_server-3.6.5/plugins
* 下载 [rabbitmq_delayed_message_exchange](https://pan.baidu.com/s/1jHNaq7W) [源](http://www.rabbitmq.com/community-plugins.html) 插件到plugins目录
* rabbitmq-plugins enable rabbitmq_delayed_message_exchange

## 用户管理
* 新增用户
<pre>
rabbitmqctl add_user &lt;username> &lt;password>
</pre>
* 删除用户
<pre>
rabbitmqctl delete_user &lt;username>
</pre>
* 修改用户密码
<pre>
rabbitmqctl change_password &lt;username> &lt;newpassword>
</pre>
* 查看用户列表
<pre>
rabbitmqctl list_users
</pre>

## 用户角色
* [角色说明](https://www.rabbitmq.com/management.html)
* 超级管理员(administrator)
* 监控者(monitoring)
* 策略制定者(policymaker) 
* 普通管理者(management) 
* 其他
* 设置用户角色
<pre>
rabbitmqctl set_user_tags &lt;username> &lt;tag> ...
</pre>

## VHOST设置
* 新增vhost
<pre>
rabbitmqctl add_vhost &lt;vhost>
</pre>
* 删除vhost
<pre>
rabbitmqctl delete_vhost &lt;vhost>
</pre>
* 查看vhost列表
<pre>
rabbitmqctl list_vhosts [&lt;vhostinfoitem> ...]
</pre>
* 设置用户权限
<pre>
rabbitmqctl set_permissions [-p &lt;vhost>] &lt;user> &lt;conf> &lt;write> &lt;read>
</pre>

## 集群设置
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
rabbitmqctl join_cluster &lt;clusternode> [--ram]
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