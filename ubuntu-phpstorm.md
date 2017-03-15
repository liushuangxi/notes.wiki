## 安装
1. 删除OpenJDK<br>
<pre>
sudo apt-get remove openjdk*
</pre>
2. 安装Java运行环境<br>
<pre>
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
</pre>
3. 设置Java环境<br>
<pre>
sudo apt-get install oracle-java8-set-default
source /etc/profile
</pre>
4. 安装Phpstrom [官方地址](http://www.jetbrains.com/phpstorm/download/)<br>
<pre>
wget https://download.jetbrains.com/webide/PhpStorm-2016.1.1.tar.gz
tar -xvf PhpStorm-2016.1.1.tar.gz
解压出来以Phpstrom开头的目录，启动文件为Phpstorm/bin/phpstorm.sh
启动：nohup Phpstorm/bin/phpstorm.sh
</pre>

## 破解
1. 获取注册码 [破解](http://idea.lanyus.com/)
2. 启动Phpstrom，选择Activation Code填入即可