## 软件
### [Elasticsearch](https://www.elastic.co/downloads)
### [Kibana](https://www.elastic.co/downloads/kibana)
### [Logstash](https://www.elastic.co/downloads/logstash)

## 单机多实例
1. 下载Elasticsearch，解压，命名为es0
2. 修改./config/elasticsearch.yml
<pre>
cluster.name: local-es
node.name: es-node-01
http.port: 9200
transport.tcp.port: 9300
discovery.zen.ping.unicast.hosts: ["127.0.0.1:9300", "127.0.0.1:9301"]
</pre>
discovery.zen.ping.unicast.hosts用于发现指定transport.tcp.port的ES
3. 安装head插件
<pre>
./plugin install mobz/elasticsearch-head
</pre>
4. 复制es0到es1
5. 修改./config/elasticsearch.yml
<pre>
cluster.name: local-es
node.name: es-node-02
http.port: 9201
transport.tcp.port: 9301
discovery.zen.ping.unicast.hosts: ["127.0.0.1:9300", "127.0.0.1:9301"]
</pre>
discovery.zen.ping.unicast.hosts用于发现指定transport.tcp.port的ES
6. 启动
<pre>
./bin/elasticsearch -d
</pre>
7. 查看集群信息
<pre>
http://localhost:9200/_plugin/head/
http://localhost:9201/_plugin/head/
</pre>