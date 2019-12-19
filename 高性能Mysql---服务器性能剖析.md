## 3.1 性能优化简介
### 3.1.1 通过性能剖析进行优化
* [pt-query-digest](https://blog.csdn.net/xiaoweite1/article/details/80299754)
### 3.1.2 理解性能剖析
* 值得优化的查询
* 异常情况
* 被掩藏的细节
## 3.2 对应用程序进行性能剖析
### 3.2.1 测量PHP应用程序
* [php-xhprof-extension](https://github.com/tideways/php-xhprof-extension)
* [xhprof](https://github.com/phacility/xhprof)
## 3.3 剖析MySQL查询
### 3.3.1 剖析服务器负载
* [percona toolkit](https://www.cnblogs.com/zishengY/p/6852280.html)
* 慢查询日志、查询日志
### 3.3.2 剖析单条查询
#### 使用 SHOW PROFILE
<pre>
set profiling=0/1;

show profiles;
show profile for query 1;

set @query_id = 1;

select state, sum(duration) as total_r, round(100 * sum(duration) / (select sum(duration) from information_schema.profiling where query_id = @query_id), 2) as pct_r, count(*) as calls, sum(duration) / count(*) as "r/call" from information_schema.profiling where query_id = @query_id group by state order by total_r desc;
</pre>
#### 使用 SHOW STATUS
#### 使用慢查询日志
#### 使用 Performance Schema
### 3.3.3 使用性能剖析 
## 3.4 诊断间歇性问题
### 3.4.1 单条查询问题还是服务器问题
* 使用 SHOW GLOBAL STATUS
* 使用 SHOW PROCESSLIST
* 使用 查询日志
## 3.5 其他剖析工具
### 3.5.1 使用 USER_STATISTICS 表
### 3.5.2 使用 strace