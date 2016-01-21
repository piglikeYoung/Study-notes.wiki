###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 20: Frame Animations with UIImageView

这一章学习UIImageView的帧动画。它类似幻灯片一张张播放图片。

## Setting up your frame animation
使用帧动画，需要准备多张类似GIF图的切图。

```swift
penguin.animationImages = walkFrames penguin.animationDuration = animationDuration / 3 penguin.animationRepeatCount = 3
```

* animationImages：这个属性存放动画图片数组

* animationDuration：动画持续的时间

* animationRepeatCount：动画重复的次数

设置好后就可以启动动画：
```swift
penguin.startAnimating()
```
