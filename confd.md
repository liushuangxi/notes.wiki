## [官方](https://github.com/kelseyhightower/confd)

## [安装](https://github.com/kelseyhightower/confd/blob/master/docs/installation.md)

### 创建confdir
<pre>
sudo mkdir -p /etc/confd/conf.d 
OR
sudo mkdir -p /etc/confd/templates
</pre>

## [模版资源](https://github.com/kelseyhightower/confd/blob/master/docs/template-resources.md)
<pre>
通过(reload_cmd/check_cmd)动态生成的新的模版资源无法自动加载
因confd启动的时候已将模版资源加载到内存后，没有再进行动态加载

https://github.com/kelseyhightower/confd/pull/332
https://github.com/kelseyhightower/confd/pull/332/commits/4e2eb7e94da569ebaf14c91e5f132d12fc672d60
</pre>

## [模版](https://github.com/kelseyhightower/confd/blob/master/docs/templates.md)

## [配置文件](https://github.com/kelseyhightower/confd/blob/master/docs/configuration-guide.md)

## [命令行](https://github.com/kelseyhightower/confd/blob/master/docs/command-line-flags.md)