## [语法](http://colobu.com/2015/01/07/Protobuf-language-guide/)

## 编译器安装
### Mac
<pre>
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null

brew install protobuf

protoc --version
</pre>

## 生成代码
### Php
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

package math;

message DivArgs {
  int64 dividend = 1;
  int64 divisor = 2;
}

message DivReply {
  int64 quotient = 1;
  int64 remainder = 2;
}

message FibArgs {
  int64 limit = 1;
}

message Num {
  int64 num = 1;
}

message FibReply {
  int64 count = 1;
}
</pre>