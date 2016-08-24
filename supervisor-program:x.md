##[说明](http://supervisord.org/configuration.html#program-x-section-settings)##

###command###
* 要执行的命令
* 程序启动时运行
* 支持相对路径
* 支持绝对路径
* 支持传递参数

###process_name###
* 程序名称
* 通常配合 _numprocs_ 使用
* 表达式
<pre>
%(program_name)s 代表 program_name
</pre>

###numprocs###
* 进程数量
* _numprocs_ > 1 时，_process_name_ 必须包含 %(process_num)s 或 %(process_num)02d

###numprocs_start###
* 启动进程数量
* _numprocs_ 默认启动的数量

###priority###
* 优先级
* 优先级高(0), 先启动，后关闭
* 优先级低(999), 先关闭，后启动

###autostart###
* 自动启动

###startsecs###
* 等待supervisor确认启动时间
* 0:不对时间做限制

###startretries###
* 重试次数

###autorestart###
* 自动重启

###exitcodes###
###stopsignal###
###stopwaitsecs###
###stopasgroup###
###killasgroup###
###user###
###redirect_stderr###

###stdout_logfile###
* 输出日志文件

###stdout_logfile_maxbytes###
###stdout_logfile_backups###
###stdout_capture_maxbytes###
###stdout_events_enabled###
###stderr_logfile###
* 错误日志文件

###stderr_logfile_maxbytes###
###stderr_logfile_backups###
###stderr_capture_maxbytes###
###stderr_events_enabled###
###environment###
###directory###
###umask###
###serverurl###