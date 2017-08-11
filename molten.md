## [官方](https://github.com/chuan-yun/Molten)

## 安装
### Zipkin安装
<pre>
Java
wget -O zipkin.jar 'https://search.maven.org/remote_content?g=io.zipkin.java&a=zipkin-server&v=LATEST&c=exec'
java -jar zipkin.jar

Docker
docker run -d -p 9411:9411 openzipkin/zipkin
</pre>
