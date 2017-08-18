## [官方](https://github.com/chuan-yun/Molten)

## 安装
### Zipkin安装
<pre>
Java
wget -O zipkin.jar 'https://search.maven.org/remote_content?g=io.zipkin.java&a=zipkin-server&v=LATEST&c=exec'
java -jar zipkin.jar

Docker
docker run -d -p 9411:9411 openzipkin/zipkin

Mac Docker https://store.docker.com/editions/community/docker-ce-desktop-mac
</pre>

### jar包内容修改
<pre>
mkdir zipkin && cd zipkin

jar xvf zipkin.jar

vim BOOT-INF/classes/zipkin-server-shared.yml
修改 STORAGE_TYPE 存储类型以及存储设置

rm -f zipkin.jar

jar c0fm zipkin.jar META-INF/MANIFEST.MF BOOT-INF/ META-INF/ org
</pre>

### [mysql 建表](https://github.com/openzipkin/zipkin/blob/5f2e29c72119fbf1623b3cb1d934e6f17892dc94/zipkin-storage/mysql/src/main/resources/mysql.sql)

### 安装Molten
<pre>
wget https://github.com/chuan-yun/Molten/archive/master.zip

unzip master.zip

phpize
./configure
make && make install
</pre>

## 配置php
<pre>
vim /etc/phpN/conf.d/molten.ini
extension=molten.so

基础配置
molten.enable                   1/0     开关
molten.service_name             ''      服务名称(自定义)
molten.tracing_cli              1/0     开关

上报模块配置
molten.report_interval          10      上报间隔
molten.report_limit             10      上报请求上限

控制模块配置
molten.notify_uri               ""

采样配置
molten.sampling_type            1/2     采样类别: 1,采样率; 2,请求数
molten.sampling_request         1       采样请求数
molten.sampling_rate            1       采样几率

追踪块配置
molten.span_format              ""      追踪块格式: zipkin/opentracing
molten.span_id_format           ""      level/random

数据模块
molten.sink_type                1       数据落地类型: 1,文件; 2,标准输入输出; 3,SYSLOG; 4,CURL发送
molten.output_type              1       输出类型: 1,全部追踪块; 2:一行输出一个块          

molten.sink_http_uri            ""
molten.sink_log_path            ""
molten.sink_syslog_unix_socket  ""
molten.sink_kafka_brokers       ""
molten.sink_kafka_topic         ""
</pre>
[配置定义](https://github.com/chuan-yun/Molten/blob/master/molten.c)

## 测试
<pre>
cd example

sh run.sh
sh complex.sh
</pre>