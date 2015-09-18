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
 
enum Theme : Int {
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

这段代码让你可以在App中使用主题。它暂时是空的，但是马上会对他进行修改。

然后，将下面这行代码添加到enum的声明前。
```swift
let SelectedThemeKey = "SelectedTheme"
```

现在，给ThemeManager添加如下方法：
```swift
static func currentTheme() -> Theme {
  if let storedTheme = NSUserDefaults.standardUserDefaults().valueForKey(SelectedThemeKey)?.integerValue {
    return Theme(rawValue: storedTheme)!
  } else {
    return .Default
  }
}
```
这儿也没有太过复杂的代码：这是你将用到的控制app的样式的主方法。它使用NSUserDefaults来持久化存储你的当前主题，每次启动App时它都会被读取。

要测试这个是否可用，可以打开AppDelegate.swift然后将下面代码添加到 application(_:didFinishLaunchingWithOptions):
```swift
println(ThemeManager.currentTheme().mainColor)
```

Build and run。你应该会在控制台看到下面的输出结果：
```swift
UIDeviceRGBColorSpace 0.94902 0.396078 0.133333 1
```
那么从现在起，你已经有三个主题，并且你可以通过ThemeManager对他们进行管理。现在是时候在App中使用他们了。

##主题添加到控件
回到Theme.swift，添加下面的方法到ThemeManager:
```swift
static func applyTheme(theme: Theme) {
  // 1 
  NSUserDefaults.standardUserDefaults().setValue(theme.rawValue, forKey: SelectedThemeKey)
  NSUserDefaults.standardUserDefaults().synchronize()
 
  // 2
  let sharedApplication = UIApplication.sharedApplication()
  sharedApplication.delegate?.window??.tintColor = theme.mainColor
}
```
这里我们过一遍上面的代码：

1.先使用NSUserDefaults持久化存储选中的主题

2.然后获取你选择的主题并且将主题的main color赋给 application’s window的tintColor 属性。关于tintColor稍后会详细讲解

然后你需要做的就是调用这个方法，在AppDelegate.swift中调用。
将之前加的 println()语句替换成下面的代码：
```swift
let theme = ThemeManager.currentTheme()
ThemeManager.applyTheme(theme)
```

Build and run。你会发现你的App明显看起来偏绿色调多了：

![pet_2](http://cdn5.raywenderlich.com/wp-content/uploads/2015/06/theme_applied1.png)

在App中随便点点；会发现各种地方都已经是这种颜色了。但是你并没有在controller或者view上面做任何修改，这个绿魔法到底是什么呢？:]

## 使用 Tint Colors
从iOS7开始，UIView 就已经暴露了tintColor属性，一般这个属性被用在app的主色调选择器和某些可交互的界面元素的交互状态。
如果你为某个view指定一个tint，那么这个tint将会自动应用到这个view的所有的子view中，因为UIWindow继承于UIView，你可以通过设定window的tintColor来定义整个app的色彩。


点击左上角的齿轮图标；一个有分段控制的 table view将会显示出来，但是当你选择不同的主题并提交时，没有东西会发生改变，是时候修改它了。
打开SettingsTableViewController.swift 然后添加下面的代码到 applyTheme()，就在dismiss()方法上面；
```swift
if let selectedTheme = Theme(rawValue: themeSelector.selectedSegmentIndex) {
  ThemeManager.applyTheme(selectedTheme)
}
```
在这你就可以调用你在 ThemeManager中加入的方法了，这个方法会通过设置UIWindow的tintColor属性来设定主题的主色调。

下一步，添加下面这些代码到viewDidLoad()方法的底部，这样做了之后，themeSelector就会在view controller第一次加载时，选中之前的被存储到 NSUserDefaults中的主题
```swift
themeSelector.selectedSegmentIndex = ThemeManager.currentTheme().rawValue
```

Build and run.点击设置按键，选择Dark主题然后提交修改。App的主色调将瞬间会从绿色变为橙色。

![pet_3](http://cdn1.raywenderlich.com/wp-content/uploads/2015/06/theme_applied2.png)

眼神锐利的读者或许已经注意到这些颜色就是定义在ThemeType的mainColor()


稍等，当你选择Dark，APP不像夜间的颜色，为了达到夜间的效果，你还需要再自定义些东西。

##自定义导航条
打开Theme.swift， 添加两个方法到Theme:
```swift
var barStyle: UIBarStyle {
  switch self {
  case .Default, .Graphical:
    return .Default
  case .Dark:
    return .Black
  }
}
 
var navigationBackgroundImage: UIImage? {
  return self == .Graphical ? UIImage(named: "navBackground") : nil
}
```
这两个方法分别是返回navigation bar的样式和背景图片给每个主题。


下一步，添加下面几行代码到applyTheme():最后
```swift
UINavigationBar.appearance().barStyle = theme.barStyle
UINavigationBar.appearance().setBackgroundImage(theme.navigationBackgroundImage, forBarMetrics: .Default)
```

好的 — 为什么是在这里设置UINavigationBar的样式，而不是在你创建UINavigationBar对象的时候设置？
UIKit有一个非正式的协议叫做UIAppearance，UIAppearance包含了很多控件信息。当你在UIKit的类中调用appearance()，它将返回一个UIAppearance的代理，当你通过这个代理设置控件的属性，所有同类型的控件属性都会被设置为一样的值。你就可以很方便的在一个地方设置控件的属性，不需要在每个控件初始化的时候都设置一遍。

Build and run。选择夜间主题，导航条会看起来更像夜间:

![pet_4](http://cdn4.raywenderlich.com/wp-content/uploads/2015/06/theme_applied3.png)

这样看起来是不是更加好看了，但是你还要做些工作。
 
下一步，你将自定义返回的按钮，iOS使用的是默认chevron符号，但是你可以写些更有兴趣的东西:]