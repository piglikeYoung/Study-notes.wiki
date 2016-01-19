###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 17: Simple 3D Animations

这一章你将学习3D动画效果。Core Animation虽然这不是一个真正的三维框架，Core Animation有很多技巧来帮助你在三维空间中位移二维的对象。换句话说，你的layers和动画仍然在二维，但你看到的像是在三维空间里面旋转和移动。

**CATransform3D**是是3D动画的属性，和**CGAffineTransform**有点类似，但是它除了提供X，Y轴外，还提提供了Z轴的。



## Creating 3D transformations

```swift
    func menuTransformForPercent(percent: CGFloat) -> CATransform3D {
        var identity = CATransform3DIdentity
        identity.m34 = -1.0/1000
        let remainingPercent = 1.0 - percent
        let angle = remainingPercent * CGFloat(-M_PI_2)
        let rotationTransform = CATransform3DRotate(identity, angle, 0.0, 1.0, 0.0)
        let translationTransform = CATransform3DMakeTranslation(menuWidth * percent, 0, 0)
        return CATransform3DConcat(rotationTransform, translationTransform)
    }
```
上述代码有点特别，以前你只需要创建方法并修改transforms，现在，你要修改类属性。
首先，CATransform3D处理layer的3D效果是通过4x4矩阵来计算的，透视效果（就是近大远小）需要设置m34，就是矩阵的第三行第四列的值。

m34负责z轴方向的translation（移动），m34= -1/D,  默认值是0，也就是说D无穷大，这意味layer in projection plane（投射面）和layer in world coordinate（坐标轴）重合了。

D越小透视效果越明显。

所谓的D，是eye（观察者）到投射面的距离。

```swift
menuViewController.view.layer.transform = menuTransformForPercent(percent)
```
设置动画到layer上。

#### Moving the layer’s anchor point
上一章说到layer默认的锚点是中心点，这里需要围绕layer的右边旋转，需要修改锚点。
```swift
menuViewController.view.layer.anchorPoint.x = 1.0
```
#### Rasterizing for efficiency

我们发现执行动画时，view之间有锯齿出现。是因为Core Animation不断重绘所有内容菜单的视图控制器和重新计算所有元素使的透视畸变，这样很不高效，因此出现锯齿边缘。

更好的解决方法是让Core Animation知道你在动画时不会修改内容菜单，让它执行一次动画后把菜单和图片缓存起来，下次直接使用。
```swift
menuViewController.view.layer.shouldRasterize = true
menuViewController.view.layer.rasterizationScale = UIScreen.mainScreen().scale
```

**shouldRasterize**让Core Animation缓存layer的内容，**rasterizationScale**是匹配当前屏幕的放大尺寸。

由于你只需要在动画的时候，打开光栅化，所以在动画完成时关闭它：
```swift
self.menuViewController.view.layer.shouldRasterize = false
```
