###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 15: Stroke and Path Animations

这一章你将学习如何制作shapes Animation，作为奖励，你会看到一个特殊的keyframe animation，你可以使用它沿任意路径运动。

## Creating interactive stroke animations
第一步先创建一个圆形layer：

```swift
    ovalShapeLayer.strokeColor = UIColor.whiteColor().CGColor
    ovalShapeLayer.fillColor = UIColor.clearColor().CGColor
    ovalShapeLayer.lineWidth = 4.0
    // NSNumber的数组，索引从1开始记，奇数位数值表示实线长度，偶数位数值表示空白长度
    ovalShapeLayer.lineDashPattern = [2, 3]
    // 设置圆的半径
    let refreshRadius = frame.size.height/2 * 0.8
    ovalShapeLayer.path = UIBezierPath(ovalInRect: CGRect(
        x: frame.size.width/2 - refreshRadius,
        y: frame.size.height/2 - refreshRadius,
        width: 2 * refreshRadius,
        height: 2 * refreshRadius)).CGPath
    layer.addSublayer(ovalShapeLayer)
```
ovalShapeLayer是CAShapeLayer对象，创建了一个半径为refreshRadius的圆。

**lineDashPattern**：设置实线的长度和空白的长度。

线段的长度跟着progress变化，为1时就是全部显现
```swift
ovalShapeLayer.strokeEnd = progress
```
**strokeStart**：设置线段开始的位置，取值从0.0~1.0
**strokeEnd**：设置线段结束的位置，取值从0.0~1.0


添加飞机图片layer
```swift
    let airplaneImage = UIImage(named: "airplane")
    airplaneLayer.contents = airplaneImage!.CGImage
    airplaneLayer.bounds = CGRect(x: 0.0, y: 0.0, width: airplaneImage!.size.width, height: airplaneImage!.size.height)
    airplaneLayer.position = CGPoint(x: frame.size.width/2 + refreshRadius, y: frame.size.height/2)
    layer.addSublayer(airplaneLayer)
    airplaneLayer.opacity = 0.0
```
飞机layer位于圆的右边，并且设置为全透明。

飞机layer的透明度也是随着progress的变化而变化
```swift
airplaneLayer.opacity = Float(progress)
```


## Animating both stroke ends

接下来我们需要让圆的路径动起来，必须通过**strokeStart**和**strokeEnd**，在**strokeEnd**方法中添加如下代码：

```swift
    // strokeStart尾随strokeEnd，形成一段有，一段没有
    let strokeStartAnimation = CABasicAnimation(keyPath: "strokeStart")
    strokeStartAnimation.fromValue = -0.5
    strokeStartAnimation.toValue = 1.0
    
    let strokeEndAnimation = CABasicAnimation(keyPath: "strokeEnd")
    strokeEndAnimation.fromValue = 0.0
    strokeEndAnimation.toValue = 1.0
    
    let strokeAnimationGroup = CAAnimationGroup()
    strokeAnimationGroup.duration = 1.5
    strokeAnimationGroup.repeatDuration = 5.0
    strokeAnimationGroup.animations = [strokeStartAnimation, strokeEndAnimation]
    ovalShapeLayer.addAnimation(strokeAnimationGroup, forKey: nil)
```
代码创建了2个动画：<br/>
* strokeStart从-0.5到1.0，从-0.5到0.0由于是负值，意味着形状是是可见的。
* strokeEnd从0.0到1.0，会显示一小段路径，因为strokeStart一直在后面追赶，追上后，路径就消失了。

创建了一个animation group，让两个动画同时运动

## Creating path keyframe animations
在第12章的时候我们知道了通过设置values属性来创建keyframe animation，这章通过path属性设置keyframe animation动画路径。

Core Animation能根据path和动画时间计算出layer的位置。

```swift
    let flightAnimation = CAKeyframeAnimation(keyPath: "position")
    flightAnimation.path = ovalShapeLayer.path
    flightAnimation.calculationMode = kCAAnimationPaced
```
代码创建了CAKeyframeAnimation，改变layer的position，不过这次是根据ovalShapeLayer.path来计算。

**calculationMode**：计算模式，其主要针对的是每一帧的内容为一个座标点的情况，也就是对anchorPoint 和 position 进行的动画。

* kCAAnimationLinear： calculationMode的默认值,表示当关键帧为座标点的时候,关键帧之间直接直线相连进行插值计算;

* kCAAnimationDiscrete： 离散的,就是不进行插值计算,所有关键帧直接逐个进行显示，就是没有动画; 

* kCAAnimationPaced： 使得动画均匀进行,而不是按keyTimes设置的或者按关键帧平分时间,此时keyTimes和timingFunctions无效; 

* kCAAnimationCubic： 对关键帧为座标点的关键帧进行圆滑曲线相连后插值计算，这里的主要目的是使得运行的轨迹变得圆滑；

* kCAAnimationCubicPaced： 看这个名字就知道和kCAAnimationCubic有一定联系,其实就是在kCAAnimationCubic的基础上使得动画运行变得均匀,就是系统时间内运动的距离相同,此时keyTimes以及timingFunctions也是无效的.

现在需要创建一个animation group来运行动画，待会要添加第二个动画
```swift
let flightAnimationGroup = CAAnimationGroup() 
flightAnimationGroup.duration = 1.5 
flightAnimationGroup.repeatDuration = 5.0 
flightAnimationGroup.animations = [flightAnimation] 
airplaneLayer.addAnimation(flightAnimationGroup, forKey: nil)
```

现在飞机layer沿着圆运动，不过飞机角度不对，添加角度动画
```swift
    let airplaneOrientationAnimation = CABasicAnimation(keyPath: "transform.rotation")
    airplaneOrientationAnimation.fromValue = 0
    airplaneOrientationAnimation.toValue = 2 * M_PI
```
添加到group里，这样动画就完成了
```swift
flightAnimationGroup.animations = [flightAnimation, airplaneOrientationAnimation]
```

## 相关文章
[CALayer Animation - Loading Indicator](http://www.devtalking.com/articles/calayer-animation-loading-lndicator/)
