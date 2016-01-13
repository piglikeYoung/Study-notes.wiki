###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

#  Chapter 4: View Animations in Practice
这一章是练习，是为了巩固前面所学的知识，顺便学习新的技巧

## Crossfading animations
交叉淡入淡出效果
```swift
    func fadeImageView(imageView: UIImageView, toImage: UIImage, showEffects: Bool) {
        UIView.transitionWithView(imageView, duration: 1.0, options: .TransitionCrossDissolve, animations: { () -> Void in
            imageView.image = toImage
            }, completion: nil)
        
        UIView.animateWithDuration(1.0, delay: 0.0, options: .CurveEaseOut, animations: { () -> Void in
            self.snowView.alpha = showEffects ? 1.0 : 0.0
            }, completion: nil)
    }
```
transition animation里面使用了.TransitionCrossDissolve，这个options在imageView改变image时有个交叉淡入淡出效果。

**你会看到transition能够被用来给没有动画效果的View的属性产生动画**

## Cube transitions
矩形变化，类似于pickView选择的效果，有点像3D效果
```swift
enum AnimationDirection: Int { 
   case Positive = 1
   case Negative = -1
}
```

```swift
func cubeTransition(label label: UILabel, text: String, direction: AnimationDirection) {
        let auxLabel = UILabel(frame: label.frame)
        auxLabel.text = text
        auxLabel.font = label.font
        auxLabel.textAlignment = label.textAlignment
        auxLabel.textColor = UIColor.redColor()
        auxLabel.backgroundColor = label.backgroundColor
        
        let auxLabelOffset = CGFloat(direction.rawValue) * label.frame.size.height/2.0
        
        auxLabel.transform = CGAffineTransformConcat(CGAffineTransformMakeScale(1.0, 0.1), CGAffineTransformMakeTranslation(0.0, auxLabelOffset))
        
        label.superview!.addSubview(auxLabel)
        
        UIView.animateWithDuration(0.5, delay: 0.0, options: .CurveEaseOut, animations: { () -> Void in
            auxLabel.transform = CGAffineTransformIdentity
            label.transform = CGAffineTransformConcat(
            CGAffineTransformMakeScale(1.0, 0.1),
            CGAffineTransformMakeTranslation(0.0, -auxLabelOffset))
            }) { _ in
                label.text = auxLabel.text
                label.transform = CGAffineTransformIdentity
                auxLabel.removeFromSuperview()
        }
    }
```
1. 先创建一个临时的label，大小样式和原来的一样
2. 设置临时label的transform，从1.0缩小为0.1，Y轴位移auxLabelOffset，添加到父控件上
3. 开启动画，先把临时label恢复原来的大小，原来的label缩小并向相反的Y轴位移，这样就有3D转换的效果，动画完成后恢复label大小，并把临时label移除

## Fade and bounce transitions
渐变位移，创建一个临时label和原来的label交替产生动画效果
```swift
func moveLabel(label: UILabel, text: String, offset: CGPoint) {
        let auxLabel = UILabel(frame: label.frame)
        auxLabel.text = text
        auxLabel.font = label.font
        auxLabel.textAlignment = label.textAlignment
        auxLabel.textColor = label.textColor
        auxLabel.backgroundColor = UIColor.clearColor()
        auxLabel.transform = CGAffineTransformMakeTranslation( offset.x, offset.y)
        auxLabel.alpha = 0
        view.addSubview(auxLabel)
                
        UIView.animateWithDuration(0.5, delay: 0.0,
        options: .CurveEaseIn, animations: {
            label.transform = CGAffineTransformMakeTranslation(
            offset.x, offset.y)
            label.alpha = 0.0
        }, completion: nil)
              
                
        UIView.animateWithDuration(0.25, delay: 0.1,
            options: .CurveEaseIn, animations: {
            auxLabel.transform = CGAffineTransformIdentity
            auxLabel.alpha = 1.0
            
            }, completion: {_ in
            //clean up
            auxLabel.removeFromSuperview()
            
            label.text = text
            label.alpha = 1.0
            label.transform = CGAffineTransformIdentity
            })
    }
```
### 补充
CGAffineTransform有几个常用的方法
```Swift
// 基于transform做的形变，实际就是个累加的动画效果
// 比如View向左移动了10，下次移动是在向左移动了10基础上移动
CGAffineTransformTranslate // 位移 
CGAffineTransformScale // 放大缩小
CGAffineTransformRotate // 角度变换


// 基于对象初始位置做的形变，就是每次的动画都是在初始位置的基础上修改不会累加
// 比如View向左移动了10，下次还是从起始位置开始
CGAffineTransformMakeTranslation
CGAffineTransformMakeScale
CGAffineTransformMakeRotation

// 把两个CGAffineTransform结合起来一起执行
CGAffineTransformConcat

// View恢复到变化之前的状态
CGAffineTransformIdentity
```

## 相关文章
[iOS UIView Animation - Practice](http://www.devtalking.com/articles/uiview-animation-practice/)