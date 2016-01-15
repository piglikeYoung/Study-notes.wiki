###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 10: Groups and Advanced Timing
上一章学习了如何单独给单个layer添加多个独立的动画，但是你想要你的动画运动同步整齐划一，不想分开计算时间每个动画，那么就使用**animation groups**

## CAAnimationGroup

```swift
    let formGroup = CAAnimationGroup()
    formGroup.duration = 0.5
    formGroup.fillMode = kCAFillModeBackwards
    formGroup.delegate = self
    formGroup.setValue("form", forKey: "name")
    
    let flyRight = CABasicAnimation(keyPath: "position.x")
    flyRight.fromValue = -view.bounds.size.width/2
    flyRight.toValue = view.bounds.size.width/2
    
    let fadeFieldIn = CABasicAnimation(keyPath: "opacity")
    fadeFieldIn.fromValue = 0.25
    fadeFieldIn.toValue = 1.0
    
    formGroup.animations = [flyRight, fadeFieldIn]
    heading.layer.addAnimation(formGroup, forKey: nil)
    
    formGroup.setValue(username.layer, forKey: "layer")
    formGroup.beginTime = CACurrentMediaTime() + 0.3
    username.layer.addAnimation(formGroup, forKey: nil)
    
    formGroup.setValue(password.layer, forKey: "layer")
    formGroup.beginTime = CACurrentMediaTime() + 0.4
    password.layer.addAnimation(formGroup, forKey: nil)
```
使用**CAAnimationGroup**代替**CAAnimation**，它也有beginTime, duration, fillMode, delegate, 和 removedOnCompletion这些属性。

**animations**是个动画数组，由于**animations**是不可变数组，所以你不可以一个个添加，需要创建一个数组一次性添加所有的动画。

## Animation easing
在chapters 1的时候学习了UIKit动画的easing，layer动画也有easing，不过和UIKit稍微有些不同。

**CAMediaTimingFunction**有些预定义的easing函数：
* kCAMediaTimingFunctionLinear：线性变化，速度不变
* kCAMediaTimingFunctionEaseIn：速度开始的时候慢，结束时快
* kCAMediaTimingFunctionEaseOut：和kCAMediaTimingFunctionEaseIn相反，开始速度快，结束时慢
* kCAMediaTimingFunctionEaseInEaseOut：开始和结束时速度慢，中间速度快
```swift
groupAnimation.timingFunction = CAMediaTimingFunction(name: kCAMediaTimingFunctionEaseIn)
```

在创建**CAMediaTimingFunction**时，有个构造器**CAMediaTimingFunction(controlPoints:(float)c1x :(float)c1y :(float)c2x :(float)c2y)**，它让你自定义你的easing函数，它是控制贝塞尔曲线的点。

### More timing options
还有一些好用的options：
* repeatCount：动画重复次数
* repeatDuration：一秒钟动画重复的次数
* autoreverses：动画是否自动回到动画起始位置
```swift
// 可以设置重复半次
flyLeft.repeatCount = 2.5
```

* speed：控制动画的速度
```swift
flyLeft.speed = 2.0
```
意味着2倍的速度完成动画，比如动画是5s，2倍时间就是2.5s完成

你也可以在layer上设置speed，因为layer和动画遵守同样的协议。
```swift
info.layer.speed = 2.0
```
**注意：速度有可能会叠加，动画设置2倍速度，layer在设置2倍，总速度就是4倍的速度**

如果你在动画的顶层ViewController的layer设置速度，它的子视图动画速度都会增加
```swift
view.layer.speed = 2.0
```

## 相关文章
[CALayer Animation - Replicator Animation](http://www.devtalking.com/articles/calayer-animation-replicator-animation/)