视图是一个命名的虚表，它由一个SQL查询来定义，可以当作表使用，视图中的数据没有实际的物理存储

### 4.7.1 视图的作用
* 用作抽象装置
* 安全层

### 4.7.2 物化视图
刷新模式
* ON DEMAND
* ON COMMIT

刷新方法
* FAST
  * 增量刷新
* COMPLETE
* FORCE
  * FAST方式 > COMPLETE方式
* NEVER