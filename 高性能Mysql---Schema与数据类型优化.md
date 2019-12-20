## 4.1 选择优化的数据类型
### 选择正确的数据类型
* 更小的通常更好
* 简单就好
  * 内建类型而不是字符串来存储日期和时间
  * 整形来存储IP地址
* 尽量避免NULL
### 整数
* 存储空间

| 类型 | 存储空间（字节） |
| ---- |:----:|
| TINYINT | 1 |
| SMALLINT | 2 |
| MEDIUMINT | 3 |
| INT | 4 |
| BIGINT | 8 |
* UNSIGNED属性
* 指定列宽，即显示字符的个数
### 实数
* MySQL支持精确类型、不精确类型
* MySQL自身实现了DECIMAL的高精度计算
* 浮点运算明显更快（CPU原生支持）
### 字符串
#### VARCHAR
* 通常来说节省存储空间
* 需要记录字符串长度
  * <= 255，1个字节
  * \> 255，2个字节
* 更新时，长度增长
  * MYISAM，将行拆成不同的片段存储
  * INNODB，需要分裂页来使行可以放进页内
* INNODB会把过长的VARCHAR存储为BLOB
#### CHAR
* 删除所有的末尾空格
#### TEXT和BLOB
* 存储空间

| 类型 | 存储空间（字节） |
| ---- |:----:|
| TINYBLOB, TINYTEXT | 2 ^ 8 |
| BLOB, TEXT | 2 ^ 16 |
| MEDIUMBLOB, MEDIUMTEXT | 2 ^ 24 |
| LONGBLOB, LONGTEXT | 2 ^ 32 |
* 只对每个列的最前max_sort_length进行排序
#### 枚举
* 存储紧凑
* 数值转换，数字<==>字符串
* 按内部整数排序，而不是定义的字符串排序
* FIELD()，自定义排序规则
* 添加、删除枚举，使用ALTER TABLE
* VARCHAR和ENUM关联查询效率比较差
### 时间和日期
TIMESTAMP 和 DATETIME 比较
* 存储空间更小，只占用一半存储空间
* 根据时区变化
* 自动更新能力
### 选择标示符（identifier）
### 特殊类型数据
IPV4地址转换
* IP转整数，INET_ATON()
* 整数转IP，INET_NTOA()
## 4.2 MYSQL schema 设计中的陷阱
* 太多的列
  * MyISAM的定长行结构和服务器的行结构相匹配，不需要转换
* 太多的关联
* 全能的枚举
* 变相的枚举
* 非此发明的NULL
## 4.3 范式和反范式
[三范式](https://blog.csdn.net/drdongshiye/article/details/80738482)
### 4.3.1 范式的优点和缺点
* 更新操作通常更快
* 很少、没有重复数据，修改的数据更少
* 表通常很小，更好的放在内存，执行操作更快
* 更少需要DISTINCT()，GROUP BY
### 4.3.2 反范式的优点和缺点
### 4.3.3 混用范式化和反范式化
## 4.4 缓存表和汇总表
* [Flexviews 物化视图](https://github.com/greenlion/swanhart-tools/tree/master/flexviews)
## 4.5 加快ALTER TABLE操作的速度
### 修改表结构过程
1. 新的结构创建一个新表
2. 旧表中查出所有数据插入到新表
3. 删除旧表
### 影子拷贝
* [online schema change](https://github.com/facebookincubator/OnlineSchemaChange)
* [pt-online-schema-change](https://github.com/percona/percona-toolkit/blob/master/bin/pt-online-schema-change)
* [Flexviews 物化视图](https://github.com/greenlion/swanhart-tools/tree/master/flexviews)
### 修改列默认值
* ALTER TABLE table_name MODIFY/CHANGE COLUMN ...... ，拷贝整个表到一个新表
* ALTER TABLE table_name ALTER COLUMN ...... ，直接修改.frm文件不涉及表数据