###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 11: Layer Springs
你已经使用过UIKit的spring动画了，layer的spring动画相对UIKit的来说有点复杂，但是Core Animation呈现一个适当的物理模拟，看起来更自然。

## Damped harmonic oscillators
阻尼谐振子
UIKit的API用起来很简单，你不需要知道它背后的工作原理。但是你已经是个Core Animation专家了，还是有必要深入了解一下的。

想象一下一个钟摆，如果没有阻力，它会一直左右的摇摆。这是一个谐振子的例子：钟摆来回移动（或振荡）相同的平衡点（钟摆静止的时候）。没有摩擦，钟摆将永远保持摆动。

但是在现实世界，系统由于摩擦而失去能量，最终在平衡点上稳定，这是一个阻尼谐振子，有力作用于（或阻尼）的振荡，所以它每一次都会慢下来，直到它停下。

振荡的时间取决于下面的参数：
* damping：这是由于空气摩擦，机械摩擦和其他外部减缓力作用于系统。
* mass：物体越重，它的振荡时间越长。
* stiffness：这是地球的引力，越大它就越难摆动。想象一下，如果你是在月球上或木星上使用这个钟摆的话，在低和高的重力情况下的运动会是完全不同的。
* initial velocity：初始速度，初始速度越大振荡时间越长

## UIKit vs. Core Animation springs
**UIView.animateWithDuration(_:delay: usingSpringWithDamping:initialSpringVelocity:options:animations: completion:)**有只有两个参数，系统根据**duration**的时间来动画。

**CASpringAnimation**设置系统的各个变量，让动画自己解决。

## Creating your first layer spring animation

```swift
let pulse = CABasicAnimation(keyPath: "transform.scale") 
pulse.damping = 2.0
pulse.fromValue = 1.25
pulse.toValue = 1.0
pulse.duration = 0.25
layer?.addAnimation(pulse, forKey: nil)
```
运行程序，发现动画有点短有点像被剪断了。

造成这样的原因是：自定义了damping值，其他的参数使用了系统的默认值，但是你告诉它只有0.25s来执行动画，但是动画的执行时间不只0.25s，所以就运行了0.25s后直接停止了。

解决方法，一旦你设置了系统变量比如**stiffness**，**damping**，就需要你问**CASpringAnimation**执行动画到底需要多长时间。
```swift
pulse.duration = pulse.settlingDuration
```
**settlingDuration**估计系统所需的时间，让系统自行计算动画时间。

## Spring animation properties
那几个属性都有默认值的<br/>

Property  | Default Value
---------------- | -------------
damping          | 10
mass             | 1.0
stiffness        | 100.0
initialVelocity  | 0.0