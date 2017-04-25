## redis cluster
* [官方教程](http://redis.io/topics/cluster-tutorial#creating-the-cluster)
* redis-server服务安装
* 启动多个redis实例
<pre>
配置文件修改如下：

port 7000
cluster-enabled yes
cluster-config-file nodes-7000.conf
cluster-node-timeout 5000
appendonly yes
</pre>
**注意：cluster-config-file文件名不可重名，重名时，服务无法启动，也不会报错**<br>
* 需要安装的服务
<pre>
1. ruby环境安装（redis-trib需要）： apt-get install ruby
2. gem的安装（**需要翻墙**）： apt-get install gem
3. ruby的redis接口安装： gem install redis
4. [redis-trib](https://github.com/antirez/redis/) 文件位置: src/redis-trib.rb
</pre>

## twemproxy
* [官方教程](https://github.com/twitter/twemproxy)
* 默认配置文件： conf/nutcracker.yml
* 需要安装的服务
<pre>
1.autoreconf服务： apt-get install dh-autoreconf
</pre>