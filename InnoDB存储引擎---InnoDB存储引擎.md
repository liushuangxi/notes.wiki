## 2.1 InnoDB存储引擎概述
## 2.2 InnoDB存储引擎的版本
![InnoDB各版本功能对比](https://upload-images.jianshu.io/upload_images/4179077-7d80bb6070471a0b.png?imageMogr2/auto-orient/strip|imageView2/2/w/750/format/webp)
## 2.3 InnoDB体系结构
![InnoDB存储引擎体系结构](https://upload-images.jianshu.io/upload_images/5304392-451053fb97782ac9.PNG?imageMogr2/auto-orient/strip|imageView2/2/w/766/format/webp)

内存池
* 维护所有进程/线程需要访问的多个内部数据结构
* 缓存磁盘上的数据，方便快速地读取
* 对磁盘文件的数据修改之前在这里缓存
* 重做日志（redo log）缓冲