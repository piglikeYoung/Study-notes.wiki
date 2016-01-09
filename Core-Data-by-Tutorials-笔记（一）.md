#### 最近看了 Raywenderlich 的 [《Core Data by Tutorials》](http://www.raywenderlich.com/store/core-data-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

## Chapter 1 :Your First Core Data App
第一章主要告诉你CoreData的大概使用，要完成以下几个任务：
* 使用Xcode的 model editor创建模型数据
* 使用CoreData添加新的数据
* 恢复数据并且把恢复后的数据展示到TableView上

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
导入CoreData（**import CoreData** 或者 **import \<CoreData/CoreData.h\>**）

**NSManagedObject**表示存储在CoreData中的单个对象，你必须使用它来创建、编辑、保存和删除您的核心数据持久存储。你很快就会看到，NSManagedObject变形。
NSManagedObject可以使用KVC的方式获取对象的属性
```swift
cell!.textLabel!.text = person.valueForKey("name") as? String
```
为什么这么做，是因为NSManagedObject不知道你定义在Data Model中属性的名字，无法通过属性名直接访问属性
```swift
func saveName(name: String) { 
  //1
  let appDelegate = UIApplication.sharedApplication().delegate as! AppDelegate
  let managedContext = appDelegate.managedObjectContext
  //2
  let entity = NSEntityDescription.entityForName("Person", inManagedObjectContext:managedContext)
  let person = NSManagedObject(entity: entity!, insertIntoManagedObjectContext: managedContext)
  //3
  person.setValue(name, forKey: "name")
  //4
  do {
     try managedContext.save()
     //5
     people.append(person)
  } catch let error as NSError {
     print("Could not save \(error), \(error.userInfo)") 
  }
}
```
#####上述代码的解释
1. CoreData保存或者回复数据需要一个对象**NSManagedObjectContext**

   CoreData保存保存一个新的对象有两个步骤：首先，把对象添加到managed object context，然后利用managed object context提交数据，       managed object context就会把它保存到硬盘中了。
   
   由于你刚开始的时候勾选了使用CoreData复选框，Xcode已经帮你生成了创建NSManagedObjectContext的代码。代码默认创建在**application delegate**中，所以你需要引用application delegate才能获取managed object context。


2. 你创建了一个新的对象并且把它插入managed object context。**NSEntityDescription**可以代表任何实体。一个实体的描述定义在model data中，在APP运行时转换为NSManagedObject

3. NSManagedObject通过KVC设置“name”属性，KVC的key必须和data model中定义的属性名完全一致，否则APP就会在运行时crash

4. managed object context调用save方法保存数据，注意save方法会抛出异常，你可以使用try关键字和do block处理异常

5. 完成了保存，并且把数据显示到TableView上

### Fetching from Core Data

```swift
override func viewWillAppear(animated: Bool) {
    super.viewWillAppear(animated)
    
    //1
    let appDelegate =
    UIApplication.sharedApplication().delegate as! AppDelegate
    
    let managedContext = appDelegate.managedObjectContext
    
    //2
    let fetchRequest = NSFetchRequest(entityName: "Person")
    
    //3
    do {
      let results =
      try managedContext.executeFetchRequest(fetchRequest)
      people = results as! [NSManagedObject]
    } catch let error as NSError {
      print("Could not fetch \(error), \(error.userInfo)")
    }
  }

```

解释上述代码：<br/>
1.恢复数据也需要managed object context，和之前一样引用application delegate的managed object context<br/>

2.NSFetchRequest是CoreData获取数据的类，它强大而灵活，它有几个设置的属性，通过设置属性过滤获取的数据。在**Chapter 4**将会详细了解数据过滤。设置获取请求的对象 或者 init(entityName:) 将获取该名称的所有对象。<br/>

3.executeFetchRequest()执行获取请求，将会返回一个结果数组。和save()一样，也会抛出异常，所以也要做类似的异常处理<br/>