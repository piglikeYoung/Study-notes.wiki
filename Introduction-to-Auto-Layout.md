###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 6: Introduction to Auto Layout
这一章介绍自动布局（Auto Layout），自动布局主要是针对大屏手机的出现做屏幕适配的技术。

一旦你把你的APP设置为自动布局，你将不能设置View的bounds，frame和center。Xcode根据自动布局的约束恢复UI，设置的bounds，frame和center会无效。

无法设置这些属性意味着你无法通过修改这些属性生成动画。你只能修改自动布局的约束来修改View，产生动画。


**如何创建自动布局的约束我就不做过多说明了**
