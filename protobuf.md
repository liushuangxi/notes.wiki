## 编译器安装
### Mac
<pre>
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null

brew install protobuf

protoc --version
</pre>

## 生成代码
### php 
<pre>
protoc --php_out=/data/ test.proto
</pre>

### [grpc_php_plugin](https://pan.baidu.com/s/1o8G5F0u)
<pre>
protoc --php_out=/data/ --plugin=protoc-gen-grpc=grpc_php_plugin test.proto
</pre>