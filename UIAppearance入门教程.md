## 2015-09-18
原文：[《UIAppearance Tutorial: Getting Started》](http://www.raywenderlich.com/108766/uiappearance-tutorial)

译者注：这篇文章是使用UIAppearance定义UI界面的入门教程

##序言
虽然iOS的拟物设计已经成为了过去式，但是这并不代表你的iOS App的控件的外观被限制在系统自有的那几个。
当然，你可以重新定义自己的控件和App的外观，在这个时候，Apple推荐开发者使用标准的UIKit控件并利用iOS提供的各种自定义的方法来达到你的效果。这样做的原因是因为UIKit控件运行效率非常高， 另外你的这些自定义的控件也会在未来的版本中表现更好的兼容性。
在这个UIAppearance的教程中，你会用一些基本的UI自定义技术美化一款寻找宠物的App使它由平常变得与众不同。

##开篇
[点击这里](http://cdn1.raywenderlich.com/wp-content/uploads/2015/06/Pet_Finder_Starter.zip)下载本教程的所用到的源码。这个App使用了很多标准UIKit控件，配色是默认的vanilla。

打开这个项目，然后看看它的结构，编译运行后，宠物查找器的主界面是这样子的：
![pet_1](http://cdn5.raywenderlich.com/wp-content/uploads/2015/07/plain-600x500.png)

APP有一个导航栏和一个标签栏。主界面显示了宠物列表；点击一个宠物会显示他的详情。同时这里有一个查找界面。一个可以让用户选择主题的界面好像是个不错的主意，我们可以从这里开始。

##支持主题
很多Apps并不能让用户选择主题，在大多数时候也并不推荐开发者去发布一个具有主题选择功能的App。如果你的app显示的内容没有控制好，你会很快发现你的App中的主题相互冲突。但是，你也许在开发阶段会想对不同
的主题进行测试来看看哪个更适合你的App,或者做一个A/B 测试来看Beta版本的用户更喜欢哪种主题。

在这个UIAppearance 教程中，你会创建几个不同的主题，然后可以看看哪个更加符合你的审美。

选择 File\New\File…然后选择 iOS\Source\Swift File。 点击Next然后将文件命名为Theme。最后点击Next并点击Create，Xcode会自动打开你创建的新文件，这个文件里只有一行代码。

删除这行代码并且用如下代码替换：
```swift
import UIKit
 
enum Theme {
  case Default, Dark, Graphical
 
  var mainColor: UIColor {
    switch self {
    case .Default:
      return UIColor(red: 87.0/255.0, green: 188.0/255.0, blue: 95.0/255.0, alpha: 1.0)
    case .Dark:
      return UIColor(red: 242.0/255.0, green: 101.0/255.0, blue: 34.0/255.0, alpha: 1.0)
    case .Graphical:
      return UIColor(red: 10.0/255.0, green: 10.0/255.0, blue: 10.0/255.0, alpha: 1.0)
    }
  }
}
```
这段代码为你的App添加了一个包含不同的主题的枚举值。从现在起，所有的主题只有特定一个mainColor

然后，添加下面的struct:
```swift
struct ThemeManager {
 
}
```