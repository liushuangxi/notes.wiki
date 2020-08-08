## 扩展安装
[pecl](https://pecl.php.net/)<br>
[php-src](https://github.com/php/php-src/tree/master/ext)<br>

## PHP7.2 Centos
https://segmentfault.com/a/1190000015781413
<pre>
#!/bin/sh
curl -o /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo

yum clean all

yum makecache

yum -y update

yum -y install git vim wget curl zsh nginx

yum -y install epel-release

yum -y install http://rpms.remirepo.net/enterprise/remi-release-7.rpm yum-utils

yum-config-manager --enable remi-php72

yum -y install php72-php php72-php-fpm php72-php-gd php72-php-json php72-php-mbstring php72-php-mysqlnd php72-php-xml php72-php-xmlrpc php72-php-opcache php72-php-pecl-redis php72-php-pecl-yaf php72-php-pecl-yac

sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

yum clean all
</pre>