## 11.1 AOF持久化的实现
### 11.1.1 命令追加
### 11.1.2 AOF文件的写入和同步
#### appendfsync
* always
* everysec
* no
## 11.2 AOF文件的载入与数据还原
1. 创建伪客户端
2. 读取写命令
3. 执行写命令
4. 循环2-3步
5. 结束 
## 11.3 AOF重写
### 11.3.1 AOF文件重写的实现
#### 多元素键，命令分割
* REDIS_AOF_REWRITE_ITEMS_PER_CMD 64
### 11.3.2 AOF后台重写
* AOF重写缓冲区