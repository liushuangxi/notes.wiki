## 类库
* [源码](http://wkhtmltopdf.org/downloads.html)
* [32位](http://pan.baidu.com/s/1eRKoLxw)
* [64位](http://pan.baidu.com/s/1o8H6S1W)

## 解压
1. 移动 lib下所有文件 移动到 /usr/local/lib
2. 移动 include下所有文件移动到 /user/local/include

## 安装php扩展
* [php-wkhtmltox](https://github.com/mreiferson/php-wkhtmltox)<br>
<pre>
  $ phpize
  $ ./configure
  $ make
  $ make install
</pre>

## 配置php.ini
<pre>
extension=phpwkhtmltox.so
检查php错误日志，查看是否有报错日志(需重启PHP进程)
</pre>

## 示例
<pre>
wkhtmltox_convert('pdf',
    array('out' => '/tmp/test_baidu.pdf'),
    array(array('page' => 'http://www.baidu.com/'))
);
</pre>

[配置说明](http://www.cs.au.dk/~jakobt/libwkhtmltox_0.10.0_doc/pagesettings.html#pagePdfGlobal)

[配置PDF](https://pan.baidu.com/s/1o8wderC)

## 命令行 [参考](https://github.com/liushuangxi/htmltopdf)
<pre>
cd wkhtmltox/bin

生成pdf
./wkhtmltopdf url url out.pdf

生成image
./wkhtmltoimage url url out.png
</pre>