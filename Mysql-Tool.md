## 性能分析
* [pt-query-digest](https://www.percona.com/get/pt-query-digest)
### 记录SQL执行记录
<pre>
set global log_output='table';

set global general_log=on;

select * from mysql.general_log;

set global general_log=off;
</pre>
### SQL执行时间分析
<pre>
set profiling=0/1;

show profiles;

show profile for query 1;

set @query_id = 1;

select state, sum(duration) as total_r, round(100 * sum(duration) / (select sum(duration) from information_schema.profiling where query_id = @query_id), 2) as pct_r, count(*) as calls, sum(duration) / count(*) as "r/call" from information_schema.profiling where query_id = @query_id group by state order by total_r desc;
</pre>