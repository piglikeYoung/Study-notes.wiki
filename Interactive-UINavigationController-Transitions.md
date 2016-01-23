###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 23: Interactive UINavigationController Transitions

上一章节学习了导航控制器的自定义过渡动画。其实你不仅可以为自己的过渡创建一个自定义动画，也可以使它与用户的行为进行交互和响应。通常，你会通过一个平移手势来推动这个动作，这是你要在本章中的方法。


## Handling the pan gesture
把轻触手势改为拖拽手势：
```swift
let pan = UIPanGestureRecognizer(target: self, action: Selector("didPan:"))
view.addGestureRecognizer(pan)
```

## Creating an interactive transition

本章节的内容是在上一章节拓展的，原本**RevealAnimator**是继承**NSObject**，现在改为**UIViewControllerInteractiveTransitioning**，这个类实现**UIViewControllerInteractiveTransitioning**协议让你设置过渡动画进行的百分比。
```swift
class RevealAnimator: UIPercentDrivenInteractiveTransition, UIViewControllerAnimatedTransitioning {
```
添加一个变量是否应该开启互动，添加一个方法处理手势：
```swift
var interactive = false
func handlePan(recognizer: UIPanGestureRecognizer) { 

}
```

回到**MasterViewController**，在扩展里面添加下面的方法
```swift
func navigationController(navigationController: UINavigationController, interactionControllerForAnimationController animationController: UIViewControllerAnimatedTransitioning) -> UIViewControllerInteractiveTransitioning? {
        
        if !transition.interactive {
            return nil
        }
        
        return transition
}
```
判断互动是否开启，返回自定义过渡动画。

在**MasterViewController**中添加手势处理
```swift
func didPan(recognizer: UIPanGestureRecognizer) {
        switch recognizer.state {
        case .Began:
            transition.interactive = true
            performSegueWithIdentifier("details", sender: nil)
            
        default:
            transition.handlePan(recognizer)
        }
}
```
当手势拖动时，开启互动，并且Push新控制器。在default里调用自定义动画手势处理。


## Calculating your animation’s progress

回到**RevealAnimator**，在手势处理方法里计算拖拽百分比
```swift
func handlePan(recognizer: UIPanGestureRecognizer) {
        let translation = recognizer.translationInView(recognizer.view!.superview!)
        // 计算拖拽的百分比（绝对值）
        var progress: CGFloat = abs(translation.x / 200.0)
        progress = min(max(progress, 0.01), 0.99)
        
        switch recognizer.state {
            case .Changed:
                // 根据百分比更新过渡动画
                updateInteractiveTransition(progress)
            case .Cancelled, .Ended:
                
                if operation == .Push {
                    // 当取消或结束又会有个动画，需要设置过渡容器的layer的beginTime
                    let transitionLayer = storedContext!.containerView()!.layer
                    transitionLayer.beginTime = CACurrentMediaTime()
                    // 拖拽百分比小于0.5，返回初始状态
                    if progress < 0.5 {
                        // 返回初始状态的速度
                        completionSpeed = -1.0
                        // 取消过渡
                        cancelInteractiveTransition()
                    } else {
                        completionSpeed = 1.0
                        // 完成过渡
                        finishInteractiveTransition()
                    }
                } else {
                    if progress < 0.5 {
                        cancelInteractiveTransition()
                    } else {
                        finishInteractiveTransition()
                    }
                }
                
                interactive = false
            default:
                break
        }
}
```
**Push代码设置了completionSpeed和layer的beginTime，是因为UIKit的bug所致，如果不设置，将没有layer动画效果。但是，假如你没有用到layer动画，比如Pop时候用了UIKit动画，就不需要设置completionSpeed和layer的beginTime。**