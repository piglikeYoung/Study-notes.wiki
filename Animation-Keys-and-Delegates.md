###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 9: Animation Keys and Delegates
前面所学的UIKit animations一旦你创建并运行动画了，你就不能使用任何方式暂停，停止或者访问它。

在Core Animation，你可以非常容易的在layer运行时停止它。

Core Animation是通过设置代理对象来获取动画开始和结束状态。

## Introducing animation delegates

**CAAnimation**和它的子类**CABasicAnimation**都已经实现了代理，你可以响应代理事件。

**CAAnimation**不需要特殊的协议，**NSObject**对象已经实现了相应的协议，你只需要重写下面两个方法：
```swift
func animationDidStart(anim: CAAnimation)
func animationDidStop(anim: CAAnimation, finished flag: Bool)
```
这两个方法定义在**NSObject**的扩展里面

```swift
flyRight.delegate = self
```
设置代理

## Key-value coding compliance
**CAAnimation**和它的子类都是兼容KVC，这就意味着你可以像操作字典一样给它添加获取值。
```swift
flyRight.setValue("form", forKey: "name") 
flyRight.setValue(heading.layer, forKey: "layer")
```
添加了两个对象，通过name来识别动画，通过layer来获取引用的layer


### Switching on key values
```swift
override func animationDidStop(anim: CAAnimation, finished flag: Bool) {
        if let name = anim.valueForKey("name") as? String {
            if name == "from" {
                let layer = anim.valueForKey("layer") as? CALayer
                anim.setValue(nil, forKey: "layer")
                
                let pulse = CABasicAnimation(keyPath: "transform.scale")
                pulse.fromValue = 1.25
                pulse.toValue = 1.0
                pulse.duration = 0.25
                layer?.addAnimation(pulse, forKey: nil)
            }
        }
    }
```
从anim中获取值，先判断name，然后拿到想要的layer添加动画。

### Animation Keys

**addAnimation(_: key:)**有两个参数，第一个参数传输一个对象，第二个参数是个String标识，让你访问并控制传输的动画。
```swift
let flyLeft = CABasicAnimation(keyPath: "position.x")
flyLeft.fromValue = info.layer.position.x + view.frame.size.width
flyLeft.toValue = info.layer.position.x
flyLeft.duration = 5.0
info.layer.addAnimation(flyLeft, forKey: "infoappear")

let fadeLabelIn = CABasicAnimation(keyPath: "opacity")
fadeLabelIn.fromValue = 0.2
fadeLabelIn.toValue = 1.0
fadeLabelIn.duration = 4.5
info.layer.addAnimation(fadeLabelIn, forKey: "fadein")
```
这是给UILabel控件添加了多个动画，说明了多个动画都是独立的，都能同事运行到同一个layer上。

* **removeAllAnimations()**可以删除所有运行的动画 
* **removeAnimationForKey(_:)**可以删除特指的动画
* **animationKeys()**返回动画的Key列表，animation对象是不可变的，所以你不能在动画时修改它。
* **animationForKey(_:)**可以根据key返回动画对象，返回的动画对象是不可变的

## 相关文章
[CALayer Animation - Loading Indicator](http://www.devtalking.com/articles/calayer-animation-loading-lndicator/)