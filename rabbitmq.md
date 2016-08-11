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