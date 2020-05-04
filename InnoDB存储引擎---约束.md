### 4.6.1 数据完整性
形式
* 实体完整性
  * Primary Key
  * Unique Key
  * 触发器
* 域完整性
  * 合适的数据类型
  * 外键（Foreign Key）约束
  * 触发器
  * DEFAULT约束
* 参照完整性
  * Primary Key
  * Unique Key
  * Foreign Key
  * Default
  * NOT NULL

### 4.6.2 约束的创建和查找
* 表建立时就进行约束定义
* 利用 ALTER TABLE 命令来进行创建约束

### 4.6.3 约束和索引的区别
约束：一个逻辑的概念，用来保证数据的完整性
索引：一个数据结构，既有逻辑上的概念，在数据库中还代表着物理存储的方式

### 4.6.4 对错误数据的约束

### 4.6.5 ENUM和SET约束

### 4.6.6 触发器和约束
触发器的作用是在执行INSERT、DELETE、UPDATE命令之前或之后自动调用SQL命令或存储过程
* 一个表最多建立6个触发器
* 按没行记录进行触发

### 4.6.7 外键约束
子表操作
* CASCADE
* SET NULL
* NO ACTION
* RESTRICT