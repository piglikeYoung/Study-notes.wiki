###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 1: Getting Started with View Animations
本章先来了解iOS的简单动画，由于UIKit的强大，做iOS的动画相对来说还是比较简单的。

## Your first animation
```swift
UIView.animateWithDuration(0.5, animations: { 
    self.heading.center.x += self.view.bounds.width
})
```
上面的UIView的产生动画的类方法**animateWithDuration(_:animations:)**
* 第一个参数，动画持续的时间
* 第二个参数，闭包，把需要执行的动画放入闭包块里
闭包里不仅仅是只能放置一个View，你可以把多个View的动画代码放进去，它都可以呈现出来。


```swift
UIView.animateWithDuration(0.5, delay: 0.3, options: [], animations: { 
    self.username.center.x += self.view.bounds.width
}, completion: nil)
```
这个方法比之前的参数要相对多些。
* duration：动画要执行的时间
* delay：动画延迟执行的时间，就是要等多久之后才开始执行动画
* options：一组动画选项，允许您自定义动画的一些方面。之后的会详细了解，目前只需要传递一个空的数组即可
* animations：执行动画的闭包
* completion：动画执行完成后执行的闭包，通常用于释放资源或者继续执行别的动画

## Animatable properties
前面了解了如何快速简便的创建View动画，但是不是所有View的属性都可以创建动画的。

#### Position and size
你可以将视图的position和frame动画化，以便使其变大、缩小或移动，下面这些属性你能够用来修改View的position和size
* bounds：能够修改View的大小
* frame：能够移动，放大，缩小View
* center：能够移动View的位置

#### Appearance
你可以改变视图的内容外观的着色背景或完全透明或半透明。
* backgroundColor：修改View的背景色
* alpha：修改这个属性，能产生淡入淡出的效果

#### Transformation
和上面的一样，Transformation调整视图大小和位置。
* transform：修改这个属性，能够修改View的旋转角度，放大缩小或者位置

## Animation options
前面提到一个**options**的参数，它能让你自定义动画。之前你只能控制动画的duration(持续时间)和delay(延迟时间)，你还可以通过options参数控制更多的东西。<br/>

**options**是个UIViewAnimationOptions集合，你可以看UIViewAnimationOptions里面定义了哪些内容。

#### Repeating
* .Repeat：包含这个选项，可以让你的动画循环播放
* .Autoreverse：这个选项是搭配.Repeat使用的，可以让你的动画反向播放

```swift
UIView.animateWithDuration(0.5, delay: 0.4, options: .Repeat, animations: { 
    self.password.center.x += self.view.bounds.width
}, completion: nil)
```
如果是要传递多个option，则改为
```swift
UIView.animateWithDuration(0.5, delay: 0.4, 
  options: [.Repeat, .Autoreverse], animations: {
     self.password.center.x += self.view.bounds.width 
}, completion: nil)
```

#### Animation easing
在现实生活中，事物不会突然的开始或结束运动，都是经过一段时间来改变它的速度，除非是它撞墙了突然间停止。<br/>
为了使动画更加接近于现实世界，需要了解**ease-in**和**ease-out**，有4个不同的 easing options

* .Linear：此选项适用于动画没有加速或减速，只做线性运动。在本书中Chapter 3的final challenge使用过一次
* .CurveEaseIn：这个选项适用于你的动画开始加速
* .CurveEaseOut：这个选项适用于你的动画结束时的减速
* .CurveEaseInOut ：此选项适用于你的动画开始加速，并适用于你的动画结束时的减速。

**.CurveEaseInOut**这个是.CurveEaseIn和.CurveEaseOut结合产生的效果，是最接近于现实的，也是UIKit默认的动画效果。

## 相关文章
[iOS UIView Animation - First Animation](http://www.devtalking.com/articles/uiview-first-animation/)