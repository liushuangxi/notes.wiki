##文档##
* [配置](http://supervisord.org/configuration.html)
* [插件](http://supervisord.org/plugins.html)

##命令##
* [supervisorctl](https://github.com/liushuangxi/notes/wiki/supervisor-supervisorctl)

##配置##
* unix_http_server
  * file
  * chmod
  * chown
  * username
  * password
* inet_http_server
  * port
  * username
  * password
* [supervisord](https://github.com/liushuangxi/notes/wiki/supervisor-supervisord)
* supervisorctl
  * serverurl
  * username
  * password
  * prompt
  * history_file
* [supervisorctl命令](https://github.com/liushuangxi/notes/wiki/supervisor-supervisorctl)
* [program:x](https://github.com/liushuangxi/notes/wiki/supervisor-program:x)
* include
  * files
* group:x
  * programs
  * priority
* fcgi-program:x
  * socket
  * socket_owner
  * socket_mode
* eventlistener:x
  * buffer_size
  * events
  * result_handler
* rpcinterface:x