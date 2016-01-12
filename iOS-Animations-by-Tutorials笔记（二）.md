###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 2: Springs
上个章节你学习了如何通过UIKit创建基本的动画，这些基本动画都是直线移动的。这一章节你将要学习如何创建复杂的动画Spring，又称为阻尼震动

## Spring animations
```swift
UIView.animateWithDuration(0.5, delay: 0.5, usingSpringWithDamping: 0.5, usingSpringWithDamping: 0.0, options: [], animations: {
   self.loginButton.center.y -= 30.0
   self.loginButton.alpha = 1.0 
}, 
completion: nil)
```
上面的方法和之前的
**animateWithDuration(_:animations:)**参数类似，多了一对参数
* usingSpringWithDamping：这个参数控制着阻尼量，接收的值从0.0到1.0。接近0阻尼越小，动画越活泼，接近1阻尼越大，动画越僵硬。
* initialSpringVelocity：这个参数控制动画的初始速度。1.0表示1s内覆盖整个动画的速度。

**Sping动画在View运动时会影响View的所有需要改变的属性，即使是alpha值，意思是View来回震荡时，alpha值也来回变化**

你可以来回修改usingSpringWithDamping和usingSpringWithDamping的值来观察动画的区别。


