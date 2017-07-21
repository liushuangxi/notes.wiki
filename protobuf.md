## [语法](http://colobu.com/2015/01/07/Protobuf-language-guide/)

## 编译器安装
### Mac
<pre>
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null

brew install protobuf

protoc --version
</pre>

## 生成代码
<pre>
protoc --php_out=/data/ test.proto
</pre>

[grpc_php_plugin](https://pan.baidu.com/s/1o8G5F0u)
<pre>
protoc --php_out=/data/ --plugin=protoc-gen-grpc=grpc_php_plugin test.proto
</pre>

## Proto(示例)
<pre>
syntax = "proto3";

message SearchRequest {
  required string query = 1;
  required int32 page_number = 2;
  required int32 result_per_page = 3;
}
</pre>