## php5

## php7 [参考](https://github.com/tideways/php-profiler-extension)
### 编译安装
<pre>
git clone https://github.com/tideways/php-profiler-extension.git
cd php-profiler-extension
phpize
./configure
make
sudo make install
</pre>

### 添加扩展
<pre>
vim /etc/php/php.ini
extension=tideways.so
添加并重启
</pre>

### 使用
<pre>
引入文件 https://github.com/liushuangxi/tools/blob/master/Linux/xhprof.php

Tools::xhprof_tideways_start();
......
Tools::xhprof_tideways_end();
</pre>

## web展示 [参考](https://github.com/phacility/xhprof)

### xhprof框架下载
<pre>
cd /data/www
git clone https://github.com/phacility/xhprof.git
</pre>

### nginx配置
<pre>
server {
    listen 80;
    server_name xhprof;

    index index.php index.htm index.html;
    root /data/www/xhprof/xhprof_html;

    location / {
        try_files $uri /index.php?$query_string;
    }

    location ~* .*\.(php|html)?$
    {
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index  index.php;
        fastcgi_split_path_info ^(.+\.php)(.*)$;
        fastcgi_param  PATH_INFO $fastcgi_path_info;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
	include        fastcgi_params;
    }

    error_log   /var/log/xhprof.log;
}
</pre>

### 配置hosts
<pre>
vim /etc/hosts
127.0.0.0 xhprof
</pre>