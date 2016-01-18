###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 16: Replicating Animations

这一章你将学习如何制作**CAReplicatorLayer**，它也是CALayer的子类，正如它的名称一样，CAReplicatorLayer可以对它自己的子Layer进行复制操作。创建了CAReplicatorLayer实例后，设置了它的尺寸大小、位置、锚点位置、背景色。

####注意
Layer的默认锚点坐标是(0.5, 0.5)，也就是Layer的中心点位置，而Layer的position又是根据锚点计算的，所以如果你设置Layer的position属性为(10, 10)，就相当于设置了Layer的中心位置为(10, 10)，并不是你期望的左上角位置。所以如果Layer想使用它父视图的坐标位置，就需要将锚点位置设置为(0, 0)，这样一来Layer的position属性标识的就是Layer左上角的位置。

## Replicating like rabbits
创建**CAReplicatorLayer**

```swift
replicator.frame = view.bounds
view.layer.addSublayer(replicator)
replicator.instanceCount = Int(view.frame.size.width / dotOffset)
replicator.instanceTransform = CATransform3DMakeTranslation(-dotOffset, 0.0, 0.0)
replicator.instanceDelay = 0.02
```
CAReplicatorLayer有三个属性，通过它们制作神奇的动画：

* instanceCount：将replicatorLayer的子Layer复制多少份，复制Layer与原Layer的大小、位置、颜色、Layer上的动画等等所有属性都一模一样。

* instanceTransform：编译运行代码我们看不到任何不同的效果，因为复制的layer是重合在一起的，所以我们需要设置每个layer的间隔。这个属性的作用是设置每个子Layer如何变化。CATransform3DMakeTranslation这个类的含义是使Layer根据X、Y、Z轴进行平移。

* instanceDelay：现在layer的运动轨迹和时刻都是一样的，这显然不是我们想要的结果，这个属性使CAReplicatorLayer中的每个子Layer的动画起始时间逐个递增。这里我们设置为0.02秒，也就是第一个长方形先执行动画，过0.02秒后第二个开始执行动画，再过0.02秒后第三个开始执行动画。



## Replicating multiple animations

接下来我们需要让layer动起来

#### Scale animation
```swift
    let scale = CABasicAnimation(keyPath: "transform")
    scale.fromValue = NSValue(CATransform3D: CATransform3DIdentity)
    scale.toValue = NSValue(CATransform3D:CATransform3DMakeScale(1.4, 15, 1.0))
    scale.duration = 0.33
    scale.repeatCount = Float.infinity
    scale.autoreverses = true
    scale.timingFunction = CAMediaTimingFunction(name: kCAMediaTimingFunctionEaseOut)
    dot.addAnimation(scale, forKey: "dotScale")
```
通过代码让dotLayer，X轴扩大1.4倍，Y轴扩大15倍，Z轴不变，无限循环次数。

#### Opacity animation
```swift
    let fade = CABasicAnimation(keyPath: "opacity")
    fade.fromValue = 1.0
    fade.toValue = 0.2
    fade.duration = 0.33
    fade.beginTime = CACurrentMediaTime() + 0.33
    fade.repeatCount = Float.infinity
    fade.autoreverses = true
    fade.timingFunction = CAMediaTimingFunction(name: kCAMediaTimingFunctionEaseOut)
    dot.addAnimation(fade, forKey: "dotOpacity")
```
改变dotLayer的透明度，淡入淡出效果。

#### Tint animation
```swift
    let tint = CABasicAnimation(keyPath: "backgroundColor")
    tint.fromValue = UIColor.magentaColor().CGColor
    tint.toValue = UIColor.cyanColor().CGColor
    tint.duration = 0.66
    tint.beginTime = CACurrentMediaTime() + 0.28
    tint.fillMode = kCAFillModeBackwards
    tint.repeatCount = Float.infinity
    tint.autoreverses = true
    tint.timingFunction = CAMediaTimingFunction(name: kCAMediaTimingFunctionEaseOut)
    dot.addAnimation(tint, forKey: "dotColor")
```
给dotLayer添加背景颜色渐变动画，执行时间是缩放动画的两倍的频率。延迟0.28s执行。

**因为dotLayer是CAReplicatorLayer复制产生的，所以上面的动画将会应用到每个dotLayer。**

## Animating CAReplicatorLayer properties

由于CAReplicatorLayer也是一个layer，所以你也可以对它的一些属性做动画。
* instanceGreenOffset，instanceRedOffset，instanceBlueOffset：每个子layer颜色值递增或递减。
* instanceAlphaOffset：每个子layer透明度递增或递减

```swift
    let initialRotation = CABasicAnimation(keyPath: "instanceTransform.rotation")
    initialRotation.fromValue = 0.0
    initialRotation.toValue = 0.01
    initialRotation.removedOnCompletion = false
    initialRotation.fillMode = kCAFillModeForwards
    initialRotation.timingFunction = CAMediaTimingFunction(name: kCAMediaTimingFunctionEaseOut)
    replicator.addAnimation(initialRotation, forKey: "initialRotation")
```
上面代码修改了每个子layer的弧度从0.0到0.01偏移。

## 相关文章
[CALayer Animation - Replicator Animation](http://www.devtalking.com/articles/calayer-animation-replicator-animation/)
