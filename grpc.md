## [protobuf](https://github.com/liushuangxi/notes/wiki/protobuf)

## 安装
### PECL
<pre>
curl -O http://pear.php.net/go-pear.phar
sudo php -d detect_unicode=0 go-pear.phar

输入1，回车，配置pear路径为：/usr/local/pear

输入4，回车，配置命令路径为：/usr/local/bin

pear version
</pre>

### Composer
<pre>
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
</pre>

### [gRPC php扩展](https://github.com/grpc/grpc/tree/master/src/php)
<pre>
sudo pecl install grpc
</pre>
vim php.ini
<pre>
extension=grpc.so
</pre>
vim composer.json
<pre>
"require": {
    "grpc/grpc": "v1.1.0"
}
</pre>
