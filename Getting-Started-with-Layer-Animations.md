###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 8: Getting Started with Layer Animations
本章介绍一个新的内容：Layer animations，它和view animations很像，你只需在设置开始时间，结束时间和动画持续时间，通过Core Animation在两者之间进行渲染。Core Animation的动画执行过程都是在后台操作的，不会阻塞主线程。

##Views vs. layers
* 每一个UIView内部都默认关联着一个CALayer，我们可用称这个Layer为Root Layer（根层）。大家看到的在UIView中显示的内容其实是在CALayer中。
* Layer其实就是一个模型类，它包含若干属性，并没有任何处理逻辑的方法，这些属性影响着显示在Layer中的内容。
* View有复杂的、各种组合的布局机制。Layer只有极简单的布局。
* View可以响应用户交互。Layer不能响应用户交互。
* View中的绘画逻辑有CPU执行。Layer中的绘画直接有GPU执行。
* View有丰富的、功能强大的子类。Layer只有很少的几个子类。
* View动画属性较少，局限性较大。Layer由于更底层、动画属性更多，所以可以实现出更灵活、更丰富的动画。

选择View animations还是Layer animations，我的建议：View animations使用在简单动画中，当你需要更多的性能或灵活性时，就选择View animations。

不用太纠结这个选择，因为你可以混合两者一起使用。

## Animatable properties
view 和 layer有一些动画属性是相同的，layer也有自身特殊的属性

### Position and size
* bounds：修改layer的大小
* position：修改layer的位置，可以单独控制某个坐标轴，比如position.x ， position.y
* transform：可以移动，放大缩小和旋转layer。甚至是3D动画

### Border
* borderColor：边框的颜色
* borderWidth：边框的宽度
* cornerRadius：边框的弧度，制作圆角

### Shadow
* shadowOffset：投影的偏移位置
* shadowOpacity：投影的透明度
* shadowPath：投影的形状，可以用来制作3D效果，让你的layer看起来像浮在不同形状和位置的投影上
* shadowRadius：投影的模糊度，这是特别有用的，当模拟运动的视图靠近或远离的表面上的投影。

### Contents
最后，这几个属性控制layer的内容如何呈现
* contents： 修改指定原TIFF或PNG数据层的内容。
* mask： 修改这个属性来建立你的形状或图像，你会用以掩盖layer的可见内容；
* opacity：layer内容透明度

上述只是你可以动画layer属性的一部分，CALayer的子类还有其他你可以动画的属性。

## Your first layer animation
```swift
let flyRight = CABasicAnimation(keyPath: "position.x") 
flyRight.fromValue = -view.bounds.size.width/2 
flyRight.toValue = view.bounds.size.width/2 
flyRight.duration = 0.5
```
CABasicAnimation是一个潜在的层动画：一个你可以选择立即运行，在稍后运行，或根本不。

因为动画并没有绑定到一个特定的layer，你可以复用这个动画，每一个layer都会独立运行一个动画的副本。也就是说每个layer都可以运行同一个动画，因为每个layer都只是运行该动画的副本。

创建动画时，你可以设置一个keyPath参数，这就是你要动画的layer属性。
fromValue和toValue就是设置开始的状态和结束的状态。duration是动画持续的时间

最后你需要把动画添加到你想要的view的layer上
```swift
heading.layer.addAnimation(flyRight, forKey: nil)
```
**addAnimation(_:forKey:)**拷贝了一个动画对象副本，并且告诉CoreAnimation在layer运行动画，forKey是为了让你之后想要改变动画或者停止动画时使用。

## More elaborate layer animations
请记住下面2个要点：

1. CABasicAnimation对象只是一个model，没有绑定在任何特殊的layer上。

2. **addAnimation(_:forKey:)**拷贝了动画对象


```swift
flyRight.beginTime = CACurrentMediaTime() + 0.3
```
使用CACurrentMediaTime()来延迟动画执行的时间

#### Using fillMode
fillMode属性是控制动画开始前和动画结束后的一些行为，默认值是**kCAFillModeRemoved**，设置这个值将不会创建预渲染对象显示在屏幕

**kCAFillModeBackwards**会展示动画开始前，第一帧的预渲染状态在屏幕上作为动画开始前的状态

**kCAFillModeForwards**会展示动画结束后，最后一帧的渲染状态在屏幕上作为动画结束后的状态，直到你移除动画

**kCAFillModeBoth**是**kCAFillModeBackwards**和**kCAFillModeForwards**的结合

## Animations vs. real content
当你有一个文本框动画时，你并没有看到文本框本身的动画；相反，你看到了一个缓存的版本，它被称为presentation layer(演示层)。当动画完成后，演示层从屏幕上移除，并再次显示文本框本体。

动画开始时，一个预渲染的动画对象取代了文本框，原来的文本字段是暂时隐藏。你触摸该预渲染动画对象不会弹出输入框，没有任何文本框应该出现的特效，因为它不是真正的文本框，只是个幻影。

动画完成后，预渲染对象从屏幕上消失，原来的文本框就会出现。

如果文本框显示的位置超出手机屏幕，你就无法看到文本框。

你可以想保留预渲染对象，不把它移除，可以设置**removedOnCompletion**为false。**removedOnCompletion**默认值是true，所以动画完成预渲染对象就被移除。当结合fillMode保留最后一帧状态来使用，就可以看到预渲染对象一直显示在屏幕上。

#### Updating the layer model
一般来说，都会把**removedOnCompletion**设置为true，即默认值，只有它移除了，真正的控件才会显示在屏幕上，还需要把控件移动到屏幕中心才能看到
```swift
username.layer.position.x = view.bounds.size.width/2
password.layer.position.x = view.bounds.size.width/2
```

## 相关文章
[CALayer Animation - Loading Indicator](http://www.devtalking.com/articles/calayer-animation-loading-lndicator/)