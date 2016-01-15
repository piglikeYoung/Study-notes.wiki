###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 12: Keyframe Animations and Struct Properties
layers的Keyframe animations和View的有些不同。View keyframe animations可以很简单的把多个独立的动画包含兼容在一起，可以动画不同的Views和属性，动画之间可以有重叠或间隙。

**CAKeyframeAnimation**只能针对layer的一个属性做动画，你可以定义不同的动画关键点，但动画之间不能有重叠或间隙。听起来**CAKeyframeAnimation**限制很多

## Introducing keyframe animations
在**CABasicAnimation**中是使用**fromValue**和**toValue**来做动画的。比如从45°到-45°，view就会按照规定的轨迹来动画。

**CAKeyframeAnimation**用一个叫**values**的数组来代替**fromValue**和**toValue**，这个values数组里面就放入动画的轨迹，你也需要提供轨迹对应的时间，时间的取值是从0.0到1.0

## Creating a layer keyframe animation


```swift
let wobble = CAKeyframeAnimation(keyPath: "transform.rotation") 
wobble.duration = 0.25
wobble.repeatCount = 4
wobble.values = [0.0, -M_PI_4/4, 0.0, M_PI_4/4, 0.0] 
wobble.keyTimes = [0.0, 0.25, 0.5, 0.75, 1.0] 
heading.layer.addAnimation(wobble, forKey: nil)
```
keyTimes的值和values的值是一一对应的，开始时间是0.0，结束时间是1.0

## Animating struct values
从上面我们可以发现，values是个数组，这就意味着它只能放基本数据类型和类，但是CALayer有好多struct属性，比如position(CGPoint),transform(CATransform3D)和bounds(CGRect)。

在Swift中Struct是一等公民，它和Class有些区别。Core Animation是一个基于C语言的Objective-C框架，那就意味着Struct处理起来非常麻烦。

为了解决这个问题，Cocoa中包含一个NSValue的类，它是Struct的拆装箱转换类，把结构体转换为对象。

```swift
let move = CABasicAnimation(keyPath: "position")
move.duration = 1.0
move.fromValue = NSValue(CGPoint: CGPoint(x: 100.0, y: 100.0)) 
move.toValue = NSValue(CGPoint: CGPoint(x: 200.0, y: 200.0))
```
当改变position的值时，可以把**CGPoint**转换为**NSValue**再赋值给fromValue。

keyframe animations也一样，把CGPoint转换为NSValue后放入数组
```swift
let flight = CAKeyframeAnimation(keyPath: "position")
    flight.duration = 12.0
    flight.values = [
        CGPoint(x: -50.0, y: 0.0),
        CGPoint(x: view.frame.width + 50.0, y: 160.0),
        CGPoint(x: -50.0, y: loginButton.center.y)].map{ NSValue(CGPoint: $0) }
    flight.keyTimes = [0.0, 0.5, 1.0]
    
    balloon.addAnimation(flight, forKey: nil)
```
**Swift使用map转换point为NSValue，你也可以用同样的方法转换其他的结构体**

## 补充
如果你只是想展示一张图片在屏幕上，不需要auto layout约束，触摸的手势点击效果，你可以简单的使用**CALayer**，不需要创建UIImageView。
```swift
let balloon = CALayer()
balloon.contents = UIImage(named: "balloon")!.CGImage 
balloon.frame = CGRect(x: 50.0, y: 0.0,width: 50.0, height: 65.0) 
view.layer.insertSublayer(balloon, below: username.layer)
```
代码中你创建了个CALayer，并且把一张图片赋值给layer的contents。
