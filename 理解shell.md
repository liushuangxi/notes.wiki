## 父子shell
* 用于登录某个虚拟控制器终端或在GUI中运行终端仿真器时所启动的默认的交互shell，是一个父shell。
* 在CLI提示符后输入/bin/bash命令或其他等效的bash命令时，会创建一个新的shell程序。这个shell程序被称为子shell(child shell)。
* ps -f 查看父子进程PID, PPID。

## 进程列表
* 你可以在一行中指定要依次运行的一系列命令。这可以通过命令列表来实现，只需要在命令之间加入分号(;)即可。
* 命令列表要想成为进程列表，这些命令必须包含在括号里。
    * ()：生成子shell执行
    * {}：**不**生成子shell执行
* 子shell判断；echo $BASH_SUBSHELL
    * 0：没有生成
    * \>=1：生成

## 后台模式
* 要想将命令置入后台模式，可以在命令末尾加上字符&。
    * 返回 [作业号] 进程ID
* 后台作业信息
    * jobs
    * jobs -l
* 作业结束，会突然在窗口显示结束信息。

## 协程
* 生成一个子shell；在这个子shell中执行命令。
* coproc (commands)
* coproc My_Job { commands; }

## 内部/外部命令
* 区分：which/type
* 外部命令
    * 创建子进程(衍生)
* 内部命令
    * history
        * !!：最近一条
        * !N：编号为N的记录
    * alias