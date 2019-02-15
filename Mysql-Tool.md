## 性能分析
* [pt-query-digest](https://www.percona.com/get/pt-query-digest)
## 监控
### 记录SQL执行记录
<pre>
set global log_output='table';

set global general_log=on;

select * from mysql.general_log;

set global general_log=off;
</pre>