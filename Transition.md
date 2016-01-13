###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 3: Transitions
前面的章节中，你知道了如何创建基于修改View的position和alpha的动画，但是你想在添加或者删除View的时候添加动画，可以吗？

Transitions是预定义的动画应用于视图。这些预定义的动画不尝试的开始和结束视图状态之间的插值。相反，你会设计动画，使各种变化的状态出现自然。

## Example transitions
为了更好的使用transitions，本章会分步教你使用transition动画
### Adding a new view
为了在添加新的View到屏幕上添加动画，你可以调用一个类似前面章节的方法，不过会有些不同
```swift
 //create new view
 let newView = UIImageView(image: UIImage(named: "banner")!) 
 newView.center = animationContainerView!.center

//add the new view via transition
 UIView.transitionWithView(animationContainerView!, duration: 0.33, 
options: [.CurveEaseOut, .TransitionFlipFromBottom],     
animations: {
   self.animationContainerView!.addSubview(newView) 
}, completion: nil)
```
你调用了**transitionWithView(_:duration: options:animations:completion:).**方法创建transition，这个方法和前面章节的方法几乎一样，只不过多了个参数View，这个View就是你要添加子控件的View。还有新的option，.TransitionFlipFromBottom。
最后在闭包里面添加子控件

这是所有的transition动画options列表
```
.TransitionFlipFromLeft 
.TransitionFlipFromRight 
.TransitionCurlUp 
.TransitionCurlDown 
.TransitionCrossDissolve 
.TransitionFlipFromTop 
.TransitionFlipFromBottom
```

### Removing a view
移除子控件的transition动画和添加子控件很像
```swift
//remove the view via transition
UIView.transitionWithView(animationContainerView!, duration: 0.33, options: [.CurveEaseOut, .TransitionFlipFromBottom], 
animations: {
   self.newView.removeFromSuperview() 
}, completion: nil)
```

### Hiding/showing a view
前面介绍都是需要一个父容器来操作子控件，但使用transition显示或隐藏View时，可以直接使用它自身来显示或隐藏
```swift
//hide the view via transition
UIView.transitionWithView(self.newView, duration: 0.33, options: [.CurveEaseOut, .TransitionFlipFromBottom], 
animations: {
   self.newView.hidden = true 
}, completion: nil)
```

### Replacing a view with another view
用一个View来替代另一个View也很简单
```swift
//replace via transition
UIView.transitionFromView(self.oldView!, toView: self.newView!, duration: 0.33, 
options: [.TransitionFlipFromTop],
completion: nil)
```

#### Tips
* 如果你觉得动画发生太快，你来不及看它的变化，你可以让你的动画速度减慢但不需要修改代码，你只需要在模拟器菜单的Debug/Toggle Slow Toggle Slow Animations ，这样动画就会非常缓慢的运动

* delay(seconds:completion:)是一个非常简便的方法来延迟执行闭包里的代码
```swift
delay(seconds: 2.0) {
  if index < self.messages.count-1 {
  self.removeMessage(index: index) } else {
      //reset form
  } 
}
```

**Transitions是动画中一个很小但很重要的知识，它是创建3D动画的唯一方式**

## 相关文章
[iOS UIView Animation - Transition](http://www.devtalking.com/articles/uiview-transition-animation/)