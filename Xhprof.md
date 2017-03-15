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