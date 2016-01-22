###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 21: Custom Presentation Controller & Device Orientation Animations

这一章学习自定义Presentation弹出控制器动画和iOS8屏幕旋转的新API。

## Implementing transition delegates
默认的Presentation弹出动画是从屏幕底部弹出新的控制器。UIKit让你自定义Presentation弹出动画，需要实现**UIViewControllerTransitioningDelegate**协议，然后重写协议的方法。每次当你present新的控制器时，UIKit都会询问代理是否使用自定义动画。

UIKit会调用animationControllerForPresentedController(:_ presentingController:sourceController:)返回一个定义过渡动画的对象，如果返回nil表示使用默认的过渡动画。

首先创建过渡动画对象：
```swift
class PopAnimator: NSObject, UIViewControllerAnimatedTransitioning { 

}
```

实现它的两个方法：
```swift
// 过渡动画时间
func transitionDuration(transitionContext: UIViewControllerContextTransitioning)-> NSTimeInterval { 

}

// 自定义动画
func animateTransition(transitionContext: UIViewControllerContextTransitioning) {

}
```

拓展**ViewController.swift**
```swift
extension ViewController: UIViewControllerTransitioningDelegate{

}
```

给目标跳转控制器设置代理：
```swift
// 在调用presentViewController方法之前
herbDetails.transitioningDelegate = self
```

Viewcontroller实现**UIViewControllerTransitioningDelegate**的方法
```swift
// 弹出时调用
func animationControllerForPresentedController( presented: UIViewController!,
presentingController presenting: UIViewController!, sourceController source: UIViewController!) -> UIViewControllerAnimatedTransitioning! {
   return transition 
}

// dismiss时调用
func animationControllerForDismissedController(dismissed: UIViewController!) -> UIViewControllerAnimatedTransitioning! {
   return nil 
}
```

#### Creating your transition animator

回到**PopAnimator.swift**创建你想要的动画：
```swift
// 动画执行时间
func transitionDuration(transitionContext: UIViewControllerContextTransitioning?) -> NSTimeInterval {
        return duration
}
```

当两者视图控制器之间的过渡期开始时，现有的视图将被添加到一个过渡容器视图，新视图控制器的视图不在容器中，需要手动添加才能显示。

过渡其实就是把旧的控制器动画移除过渡容器，新的控制器添加到过渡容器上。
```swift
let containerView = transitionContext.containerView()!
let toView = transitionContext.viewForKey(UITransitionContextToViewKey)!
```
上面代码，**containerView**拿到过渡容器，**viewForKey**通过key拿到将要显示控制器的view。

transition context 有两个方法来获取两个过渡对象的：
* viewForKey(): 通过key获取新的，旧的控制器的view，key是**UITransitionContextFromViewKey**和**UITransitionContextToViewKey**

* viewControllerForKey(): 通过key获取新的，旧的控制器，key是
**UITransitionContextFromViewControllerKey**和**UITransitionContextToViewControllerKey**

```swift
containerView.addSubview(toView) 
toView.alpha = 0.0

UIView.animateWithDuration(duration, animations: {
	toView.alpha = 1.0 

}, completion: { _ in
	transitionContext.completeTransition(true) 

})
```
上面代码是个简单的过渡动画，在最后记住transition context调用**completeTransition()**，告诉你的过渡动画已经完成，UIKit就会释放相关的控制器。

#### 坐标轴转换
```swift
// 把一个矩形从接收者(通常是转换视图的父控件)的坐标系转换到另一个视图（view）的坐标系中.
// 注：若view参数为空，则转换为窗口（window）的坐标系；接收者与view都必须是同一窗口（window）的对象。
//  transition.originFrame = selectedImage!.superview!.convertRect(selectedImage!.frame, toView: view)
transition.originFrame = selectedImage!.superview!.convertRect(selectedImage!.frame, toView: nil)
```

## Device orientation transition

iOS8新出了屏幕旋转API**viewWillTransitionToSize(_:coordinator:)**，不需要竖屏和横屏分别布局，你只需要根据控制器的宽高做出改变

在控制器重写**viewWillTransitionToSize(_:coordinator:)**
```swift
override func viewWillTransitionToSize(size: CGSize, withTransitionCoordinator coordinator: UIViewControllerTransitionCoordinator) {
        super.viewWillTransitionToSize(size, withTransitionCoordinator: coordinator)
        
        coordinator.animateAlongsideTransition({ context in
            self.bgImage.alpha = (size.width > size.height) ? 0.25 : 0.55
            self.positionListItems()
            }, completion: nil)
}
```
* size：告诉你控制器将要过渡到的大小
* coordinator：过渡对象，获取过渡的属性

添加额外的动画使用coordinator的**animateAlongsideTransition:completion:**方法。coordinator可以和transitionContext一样拿到新的，旧的过渡控制器，只是两者是一样的控制器，不过你可以改变过渡动画时间。