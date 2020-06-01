## 3.1 参数文件
文件位置查找

<pre>
mysql --help | grep my.cnf
</pre>
找不到配置文件的时候，会以编译时指定的默认值和源代码中指定的默认值为准
### 3.1.1 什么是参数
### 3.1.2 参数类型
* 动态参数（实例生命周期中可以修改）
  * 全局级别（global）
  * 会话级别（session）
* 静态参数（实例生命周期中不可修改）

> 动态参数修改命令
<pre>
SET
| [global | session] system_var_name = expr
| [@@global. | @@session. | @@] system_var_name = expr
</pre>

## 3.2 [日志文件](https://github.com/liushuangxi/notes/wiki/InnoDB存储引擎---日志文件)

## 3.3 套接字文件
参数
* socket（文件位置）
## 3.4 pid文件
参数
* pid_file（文件位置）
## 3.5 表结构定义文件
\.frm文件

## 3.6 [InnoDB存储引擎文件](https://github.com/liushuangxi/notes/wiki/InnoDB存储引擎---InnoDB存储引擎文件)