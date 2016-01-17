###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 14: Gradient Animations

这一章通过经典的iPhone解锁界面来学习Gradient Animations

## Drawing your first gradient
```swift
gradientLayer.startPoint = CGPoint(x: 0.0, y: 0.5)
gradientLayer.endPoint = CGPoint(x: 1.0, y: 0.5)
```
既然CAGradientLayer可以绘制出渐变颜色的效果，那自然有颜色渐变的方向，所以这两行代码的作用就是设置颜色渐变的起始点和结束点，这两个属性共同决定了颜色渐变的方向。

CAGradientLayer是通过起始点和结束点的坐标位置来决定颜色渐变的方向的，起始点的默认值是(0.5, 0)，结束点的默认值是(0.5, 1)，也就是说默认的颜色渐变方向是沿垂直中线从上往下渐变的，我们在这里将它改成了沿水平中线从左往右渐变。

```swift
let colors = [
        UIColor.blackColor().CGColor,
        UIColor.whiteColor().CGColor,
        UIColor.blackColor().CGColor
    ]
gradientLayer.colors = colors
```

CAGradientLayer的colors属性类型是一个数组[AnyObject]，这就意味着我们可以实现多个颜色的渐变效果，并且可以规定各个颜色的顺序。不过在我们这个示例中我们只需要两种颜色，不过需要注意的是虽然颜色只有两种，但是整个颜色渐变的过程中有三个原色点，那就是黑、白、黑，所以我们在这个数组中也需要按照原色点的数量和顺序添加相应的颜色，哪怕颜色都是一样的。

我们既然设置了渐变的三个原色，那么就要对这原色出现的位置进行设置，接着添加如下代码：
```swift
let locations = [
        0.25,
        0.5,
        0.75
    ]
gradientLayer.locations = locations
```
从上述代码中不难看出，我们将第一个黑色原色出现的位置设置在了整个Layer长度的十分之二点五的位置，第二个白色原色在中间，第三个黑色原色在十分之七点五的位置。

```swift
gradientLayer.frame = bounds
layer.addSublayer(gradientLayer)
```
设置gradientLayer的frame，并添加到view的layer上

## Animating gradients

接下来我们需要让颜色渐变动起来，先创建一个方法gradinetAnimate()，在方法中添加如下代码：

```swift
let gradientAnimation = CABasicAnimation(keyPath: "locations")
gradientAnimation.fromValue = [0.0, 0.0, 0.25]
gradientAnimation.toValue = [0.75, 1.0, 1.0]

gradientAnimation.duration = 3.0
gradientAnimation.repeatCount = Float.infinity
gradientLayer.addAnimation(gradientAnimation, forKey: nil)
```

首先，创建了一个locations类型的动画实例gradientAnimation，将fromValue属性，也就是起始位置的属性设置为[0, 0, 0.25]，它的意思是动画开始前（现在有三个原色黑，白，黑），黑色、白色这两个原色的位置在整个Layer的最前端，第二个黑色原色在0.25的位置。

而结束位置toValue，将白色和第二个黑色原色位置设置在整个Layer的末端，第一个黑色原色在0.75的位置。

总的来说第一个黑色从0运动到0.75，白色从0运动到1，第二个黑色从0.25运动到1。

然后设置动画时间为3s，重复次数无限次。gradientLayer添加gradients动画。

从运行效果上看，动画的渐变梯度有点短，所以我们增加gradientLayer的宽度：

```swift
gradientLayer.frame = CGRect(x: -bounds.size.width, y: bounds.origin.y, width: 3 * bounds.size.width, height: bounds.size.height)
```

## Creating a text mask
现在我们要添加文字，先创建文字的样式
```swift
let textAttributes: [String: AnyObject] = {
        let style = NSMutableParagraphStyle()
        style.alignment = .Center
        
        return [
            NSFontAttributeName:UIFont(name: "HelveticaNeue-Thin", size: 28.0)!,
            NSParagraphStyleAttributeName: style
        ]
    }()
```

添加文字是通过graphics来画到内存里，生成一张图片放置到maskLayer上
```swift
UIGraphicsBeginImageContextWithOptions(frame.size, false, 0)
text.drawInRect(bounds, withAttributes: textAttributes)
// 获取文字图片
let image = UIGraphicsGetImageFromCurrentImageContext()
UIGraphicsEndImageContext()
```

现在创建gradientLayer的mask
```swift
let maskLayer = CALayer()
maskLayer.backgroundColor = UIColor.clearColor().CGColor
maskLayer.frame = CGRectOffset(bounds, bounds.size.width, 0)
maskLayer.contents = image.CGImage
        
gradientLayer.mask = maskLayer
```
用CALayer默认初始化一个masklayer。然后，你设置了一个完全透明的背景，因为你将使用该layer作为mask。然后，右移一个view宽度，mask将显示在渐变的中心。这是必要的，因为你的“拉伸”梯度是目前三倍的可视视图。最后，将对象直接赋值给该layer的mask。

## 相关文章
[CALayer Animation - Gradient Animation](http://www.devtalking.com/articles/calayer-animation-gradient-animation/)
