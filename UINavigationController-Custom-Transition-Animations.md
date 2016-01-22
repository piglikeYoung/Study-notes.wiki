###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 22: UINavigationController Custom Transition Animations

这一章学习UINavigationController的Push和Pop过渡动画。

## Custom navigation transitions

自定义的navigation transitions和上一章的自定义presenting动画很相似。它也是实现协议**UINavigationControllerDelegate**并且给NavigationController设置代理。每次Push或者Pop都会询问代理使用默认动画还是自定义动画。


## The navigation controller delegate
首先创建过渡动画对象：
```swift
class RevealAnimator: NSObject, UIViewControllerAnimatedTransitioning { 

}
```

实现它的两个方法：
```swift
// 过渡动画时间
func transitionDuration(transitionContext: UIViewControllerContextTransitioning)-> NSTimeInterval {
return 0 

}

// 自定义动画
func animateTransition(transitionContext: UIViewControllerContextTransitioning) {

}
```

拓展**ViewController.swift**
```swift
extension ViewController: UINavigationControllerDelegate{

}
```

给NavigationController设置代理：
```swift
navigationController?.delegate = self
```

Viewcontroller实现**UIViewControllerTransitioningDelegate**的方法
```swift
func navigationController(navigationController: UINavigationController, animationControllerForOperation operation: UINavigationControllerOperation, fromViewController fromVC: UIViewController, toViewController toVC: UIViewController) -> UIViewControllerAnimatedTransitioning? {
        
        transition.operation = operation
        return transition
}
```
参数：
* navigationController：这个是为了区分导航控制器，当你的对象有多个导航控制器时，这基本是不可能的，但你仍然需要保留可能性。

* operation：Push或者Pop

* fromVC：当前要被Push覆盖的控制器

* toVC：当前要Push的控制器
方法支持多个不同的控制Push或Pop动画。


## Adding a custom reveal animation


```swift
func animateTransition(transitionContext: UIViewControllerContextTransitioning) {
        
        if operation == .Push {
        
            storedContext = transitionContext
            
            let fromeVC = transitionContext.viewControllerForKey(UITransitionContextFromViewControllerKey) as! MasterViewController
            
            let toVC = transitionContext.viewControllerForKey(UITransitionContextToViewControllerKey) as! DetailViewController
            
            transitionContext.containerView()?.addSubview(toVC.view)
            
            let animation = CABasicAnimation(keyPath: "transform")
            animation.fromValue = NSValue(CATransform3D: CATransform3DIdentity)
            animation.toValue = NSValue(CATransform3D: CATransform3DConcat(CATransform3DMakeTranslation(0.0, -10.0, 0.0),
                CATransform3DMakeScale(150.0, 150.0, 1.0)))
            animation.duration = animationDuration
            animation.delegate = self
            animation.fillMode = kCAFillModeForwards
            animation.removedOnCompletion = false
            animation.timingFunction = CAMediaTimingFunction(name: kCAMediaTimingFunctionEaseIn)
            
            fromeVC.logo.addAnimation(animation, forKey: nil)
            toVC.maskLayer.addAnimation(animation, forKey: nil)
            
            let fadeIn = CABasicAnimation(keyPath: "opacity")
            fadeIn.fromValue = 0.0
            fadeIn.toValue = 1.0
            fadeIn.duration = animationDuration
            toVC.view.layer.addAnimation(fadeIn, forKey: nil)
        } else {
            let fromView = transitionContext.viewForKey(UITransitionContextFromViewKey)!
            let toView = transitionContext.viewForKey(UITransitionContextToViewKey)!
            
            transitionContext.containerView()?.insertSubview(toView, belowSubview: fromView)
            
            UIView.animateWithDuration(animationDuration, delay: 0.0, options: .CurveEaseIn, animations: { () -> Void in
                fromView.transform = CGAffineTransformMakeScale(0.01, 0.01)
                }, completion: { _ in
                    transitionContext.completeTransition(!transitionContext.transitionWasCancelled())
                })
        }
        
    }
```
代码和上一章的很相似，只是动画效果不一样。动画设置了代理，在动画结束的代理方法中告诉UIKit过渡动画已经完成。
```swift
override func animationDidStop(anim: CAAnimation, finished flag: Bool) {
        if let context = storedContext {
            // 判断过渡动画是否取消，没取消就完成
            context.completeTransition(!context.transitionWasCancelled())
        
            let fromVC = context.viewControllerForKey(UITransitionContextFromViewControllerKey) as! MasterViewController
            fromVC.logo.removeAllAnimations()
        }
        
        storedContext = nil
}
```
