###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 13: Shapes and Masks
这章介绍CAShapeLayer，它是CALayer的子类，能画各种形状。画形状是通过**CGPath**来设置。
* path：变形层的形成不同的形状。
* fillColor：更改填充颜色不同的颜色。
* lineWidth：画线的宽度

## Finishing up the avatar view
```swift
//ui
  let photoLayer = CALayer()
  let circleLayer = CAShapeLayer()
  let maskLayer = CAShapeLayer()
  let label: UILabel = {
    let label = UILabel()
    label.font = UIFont(name: "ArialRoundedMTBold", size: 18.0)
    label.textAlignment = .Center
    label.textColor = UIColor.blackColor()
    return label
    }()
```

* photoLayer：图片layer
* circleLayer：圆弧layer
* maskLayer：图层layer

```swift
override func didMoveToWindow() {
	// UIView添加图片layer
    layer.addSublayer(photoLayer)
    // 图片layer添加图层
    photoLayer.mask = maskLayer
    // UIView添加圆弧layer
    layer.addSublayer(circleLayer)
    addSubview(label)
  }
```


## Creating the bounce-off animation

```swift
func bounceOffPoint(bouncePoint: CGPoint, morphSize: CGSize) {
        // 保存原来的Center
        let originalCenter = center
        // 向屏幕中心运动动画
        UIView.animateWithDuration(animationDuration, delay: 0.0, usingSpringWithDamping: 0.8, initialSpringVelocity: 0.0, options: [], animations: { () -> Void in
            self.center = bouncePoint
            }) { _ in
                // 是否允许变成方形框
                if self.shouldTransitionToFinishedState {
                    self.animateToSquare()
                }
        }
        
        // 回到原位动画
        UIView.animateWithDuration(animationDuration, delay: animationDuration, usingSpringWithDamping: 0.7, initialSpringVelocity: 1.0, options: [], animations: { () -> Void in
            self.center = originalCenter
            }) { _ in
                delay(seconds: 0.1, completion: { _ in
                    // 如果变成方形不再重复bounceOffPoint动画
                    if !self.isSquare {
                        self.bounceOffPoint(bouncePoint, morphSize: morphSize)
                    }
                })
        }
        
        
        let morphedFrame = (originalCenter.x > bouncePoint.x) ?
            
            CGRect(x: 0.0, y: bounds.height - morphSize.height,
                width: morphSize.width, height: morphSize.height):
            
            CGRect(x: bounds.width - morphSize.width,
                y: bounds.height - morphSize.height,
                width: morphSize.width, height: morphSize.height)
        
        // layer动画
        let morphAnimation = CABasicAnimation(keyPath: "path")
        morphAnimation.duration = animationDuration
        // 根据矩形框的内切圆画曲线
        morphAnimation.toValue = UIBezierPath(ovalInRect: morphedFrame).CGPath
        morphAnimation.timingFunction = CAMediaTimingFunction(name: kCAMediaTimingFunctionEaseOut)
        
        circleLayer.addAnimation(morphAnimation, forKey: nil)
        maskLayer.addAnimation(morphAnimation, forKey: nil)
    }
```

```swift
func animateToSquare() {
        self.isSquare = true
        // 变为矩形
        let squarePath = UIBezierPath(rect: self.bounds).CGPath
        let morph = CABasicAnimation(keyPath: "path")
        morph.duration = 0.25
        morph.fromValue = circleLayer.path
        morph.toValue = squarePath
        
        circleLayer.addAnimation(morph, forKey: nil)
        maskLayer.addAnimation(morph, forKey: nil)
        
        circleLayer.path = squarePath
        maskLayer.path = squarePath
    }
```