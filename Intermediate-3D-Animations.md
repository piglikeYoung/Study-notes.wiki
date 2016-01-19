###最近看了 Raywenderlich 的 [《iOS Animations by Tutorials》](http://www.raywenderlich.com/store/ios-animations-by-tutorials)，来做个读书笔记，感兴趣请支持正版。

# Chapter 18: Intermediate 3D Animations

上一章你已经初步了解了3D Animations

这一章你将学习创建更多的3D Animations。

## Exploring the starter project

```swift
for image in images { 
   image.layer.anchorPoint.y = 0.0 
   image.frame = view.bounds
   view.addSubview(image) 
}
```
修改每个imageViews的Y轴锚点。

在前一章中，单一的视图中调整了transform，然后在三维空间中旋转。但如果有多个视图需要设置transform，你可以利用他们的父view批量设置：

```swift
var perspective = CATransform3DIdentity 
perspective.m34 = -1.0/250.0 
view.layer.sublayerTransform = perspective
```
这里你使用**sublayerTransform**给viewController所有的子layer统一设置perspective。

## Transforming the gallery

```swift
    var imageYOffset: CGFloat = 50.0
    
    for subview in view.subviews {
        if let image  = subview as? ImageViewCard {
            var imageTransform = CATransform3DIdentity
            
            imageTransform = CATransform3DTranslate(imageTransform, 0.0, imageYOffset, 0.0)
            
            imageTransform = CATransform3DScale(imageTransform, 0.95, 0.6, 1.0)
            
            imageTransform = CATransform3DRotate(imageTransform, CGFloat(M_PI_4/2), -1.0, 0.0, 0.0)
            
            
            let animation = CABasicAnimation(keyPath: "transform")
            animation.fromValue = NSValue(CATransform3D:image.layer.transform)
            animation.toValue = NSValue(CATransform3D: imageTransform)
            animation.duration = 0.33
            
            image.layer.addAnimation(animation, forKey: nil)
            
            image.layer.transform = imageTransform
            
            image.didSelect = selectImage
            
            imageYOffset += view.frame.height / CGFloat(images.count)
        }
    }
```
循环view的子视图，获取想要的类型，然后设置3D动画。
