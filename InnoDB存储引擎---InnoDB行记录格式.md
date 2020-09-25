行记录格式
 文件格式 | 行记录格式 | 差异  
-|-|-
 Antelope | Redundant | CHAR的NULL值占空间
 Antelope | Compact | CHAR、VARCHAR的NULL值都不占空间
 Barracuda | Compressed | 
 Barracuda | Dynamic | 

### 4.3.1 Compact行记录格式
结构
* 变长字段长度列表
  * 非NULL的变长字段
  * 按照列的顺序逆序放置
* NULL标志位
  * 只占有NULL标志位，实际存储不占任何空间
  * 包含CHAR、VARCHAR
* 记录头信息
* 隐含数据
  * RowID
  * TransactionID
  * Roll Pointer
* 列数据
  * 第1列
  * 第2列

### 4.3.2 [Redundant](https://dev.mysql.com/doc/internals/en/innodb-overview.html)
结构
* 字段长度偏移列表
  * 按照列的顺序逆序放置
* 记录头信息
  * n_fields
    * 占10位
    * 列的数量（1024-1）
* 隐含数据
  * RowID
  * TransactionID
  * Roll Pointer
* 列数据
  * 第1列
  * 第2列

NULL值处理
* CHAR 占用存储空间
* VARCHAR 不占用存储空间

### 4.3.3 行溢出数据
varchar
* 最多存储65532字节（所有varchar列）

保存位置（varchar\text）
* 数据页，长度小于等于8090字节（保证一个页中可以放入两条数据）
* BLOB页，长度大于8090字节

### 4.3.4 Compressed和Dynamic行记录格式
> Antelope（Compact\Redundant）：保留前768字节

> Barracuda（Compressed\Dynamic）：只存放20字节指针

### 4.3.5 CHAR的行存储
> 多字节字符集的情况下，CHAR和VARCHAR的实际行存储基本没有区别