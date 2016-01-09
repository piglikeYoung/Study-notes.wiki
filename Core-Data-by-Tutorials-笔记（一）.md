#### 最近看了 Raywenderlich 的 [《Core Data by Tutorials》](http://www.raywenderlich.com/store/core-data-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

## Chapter 1 :Your First Core Data App
第一章主要告诉你CoreData的大概使用，要完成以下几个任务：
* 使用Xcode的 model editor创建模型数据
* 使用CoreData添加新的数据
* 过滤数据并且把过滤后的数据展示到TableView上

### Getting started
在创建project的时候，会有个弹框选项让你勾选是否使用CoreData，不是所有的Xcode templates都有选项勾选CoreData。在Xcode7只有`Master-Detail Application`和`Single View Application`模板有`Use Core Data`复选框

### Modeling your data
一般我们在APP中创建的数据都是存储在内存中，所以当APP关闭或者被杀死后，数据就会被清空，下次打开APP时上次的数据就不复存在了，要想持久化存储数据就需要到CoreData了。

**managed object model**是CoreData在硬盘上表示数据的方式。CoreData默认使用SQLite数据库作为持久化存储，**managed object model**就类似数据库的一张表

点击**XXXXXX.xcdatamodeld**文件，你会看到model的编辑器，你可以在里面添加对象，对象属性和对象关系。

* **entity** 是CoreData定义的一个类，在关系型数据库中，一个entity对应一张表
* **attribute** 属性是连接到特定实体的信息的一部分。比如，一个职员有名字，职位和薪水属性。在数据库中，一个属性对应表中的字段
* **relationship** 关系是关联多个对象，在CoreData中，有一对一的关系和一对多的关系，比如一个员工有一个经理，反过来一个经理有多个员工

### Saving to Core Data
导入CoreData（**import CoreData** 或者 **import <CoreData/CoreData.h>**）