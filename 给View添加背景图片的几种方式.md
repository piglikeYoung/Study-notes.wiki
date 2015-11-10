##0x01
UIView是iOS开发最基础的控件，每当自定义控件的时候都会继承自它，但它只有backgroundColor设置背景色的属性，没有设置背景图片的属性，所以给它添加背景图片有以下几种方式

##0x02
####1.直接创建UIImageView添加到View上面，这种方式是最简洁的
```objc
[[UIImageView alloc] initWithImage:[UIImage imageNamed:@"bg_dealcell"]];
```
通过这种方式创建的图片是拉伸<br/>
![UIViewStretch](http://7xl1d6.com1.z0.glb.clouddn.com/Snip20151110_UIViewStretch.jpg)

####2.通过backgroundColor属性创建背景图片
```objc
self.backgroundColor = [UIColor colorWithPatternImage:[UIImage imageNamed:@"bg_dealcell"]];
```
通过这种方式创建的图片是平铺<br/>
![UIViewPattern](http://7xl1d6.com1.z0.glb.clouddn.com/Snip20151110_UIViewPattern.jpg)

####3.自定义的UIView重写drawRect方法
```objc
- (void)drawRect:(CGRect)rect {
    // 平铺
//    [[UIImage imageNamed:@"bg_dealcell"] drawAsPatternInRect:rect];
    // 拉伸
    [[UIImage imageNamed:@"bg_dealcell"] drawInRect:rect];
}
```