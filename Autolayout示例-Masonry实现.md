## 2015-08-23
Autolayout很早的时候就苹果已经推出了，但是刚开始Xcode支持不是很好，再加上手机屏幕还没有变大，
一直都是使用Frame+各种魔法数字计算控件的位置，自从6和6P出来后，不得不适配了，但是使用storyboard对于团队开发来说很糟糕，
所以还是更多使用手码的方式布局，至于为什么用[Masonry](https://github.com/SnapKit/Masonry)，因为好用。

##文章说明
这篇文章的例子是根据[@土土哥的技术Blog](http://tutuge.me/tags/iOS/)中的
[有趣的Autolayout示例-Masonry实现](http://tutuge.me/2015/05/23/autolayout-example-with-masonry/)
和[有趣的Autolayout示例2-Masonry实现](http://tutuge.me/2015/08/08/autolayout-example-with-masonry2/)这两篇文章提供的例子，
自己重写，所以代码会和原文的有点差别，但效果都一样。详细说明请看原文，在这我就说明每个例子的主要思想。

###Case1
Case1主要是为了说明`Content Compression Resistance(内容抗压缩优先级)`和`Content Hugging(内容拒绝拉伸的优先级)`的使用，
如果 Constraint 发生冲突时，会先找优先级高的UIView，
满足优先级高的UIView 的Constraint 后再依次找优先级低的 Constraint 满足，
最后改变 View 的 Frame。如果发生多个 Constraint不能同时满足的情况，就发生了Unsatisfiable Constraints的错误）

*   Content Compression Resistance(内容抗压缩优先级)说白了就是`不许挤我！`的意思，他的优先级越高，越不“容易”被压缩，
也就是说，当整体的空间装不小所有的View的时候，Content Compression Resistance优先级高的，
显示的内容越完整。Case1里面设置label1的content compression 为250，设置label2的content compression 为1000
当label2的长度越来越长，将要超过contentView的宽度时，会把label1挤没了。
设置优先级还能针对`垂直方向(Vertical)`和`水平方向(Horizontal)`
```objc
// 设置label1的content compression 为250
[label1 setContentCompressionResistancePriority:UILayoutPriorityDefaultLow forAxis:UILayoutConstraintAxisHorizontal];
```
*   Content Hugging(内容拒绝拉伸的优先级)说白了就是`抱紧！`的意思，这个属性的优先级越高，整个View就要越“抱紧”View里面的内容。
也就是View的大小不容易被拉伸。举例，
当View1和View2约束高度40且两者相距20，View1在父控件的顶部(导航栏位置)，View2在父控件的底部(ToolBar位置)，布局完成总有一个View
的高度会被拉伸，如果需要指定某个View拉伸，只需要把它的Content Hugging优先级调低，Content Hugging优先级低的容易被拉伸，
它的高度就会变化。
设置优先级也能能针对`垂直方向(Vertical)`和`水平方向(Horizontal)`
```objc
// 设置label1的content hugging 为1000
[label1 setContentHuggingPriority:UILayoutPriorityRequired forAxis:UILayoutConstraintAxisHorizontal];
```

###Case2
Case2主要说明父控件的size可以由它的子控件size确定，当隐藏某个子控件，父控件size也会随着变化，详细请看代码

###Case3
Case3主要说明`multipliedBy`函数，用来设置multipler属性(比例)
```objc
// 宽度为父view的宽度的一半
make.width.equalTo(_containerView.mas_width).multipliedBy(0.5);
```

###Case4
Case4主要说明高度变化的tableViewCell，对tableViewCell的内容进行自动布局，
当对多行的UILabel进行自动布局的时候一定要设置`preferredMaxLayoutWidth`属性，否则自动布局不成功，

```objc
// 计算UILabel的preferredMaxLayoutWidth值，多行时必须设置这个值，否则系统无法决定Label的宽度
// 自动布局Cell的最大宽度=屏幕的宽度-头像左间距4-头像width44-文字左间距4-文字右间距4
CGFloat preferredMaxWidth = [UIScreen mainScreen].bounds.size.width - 4 - 44 - 4 - 4;
contentLabel.preferredMaxLayoutWidth = preferredMaxWidth; // 多行时必须设置
```
####还有iOS 8大大简化了Cell的高度计算，只要设置好Cell的约束，添加下面几行代码
```objc
tableView.rowHeight = UITableViewAutomaticDimension;
tableView.estimatedRowHeight = 80;
```

```objc
- (CGFloat)tableView:(UITableView *)tableView heightForRowAtIndexPath:(NSIndexPath *)indexPath {
    // 只用返回这个！
    return UITableViewAutomaticDimension;
}
```

###Case5
Case5主要说明怎么显示和隐藏`topLayoutGuide`和`bottomLayoutGuide`<br/>
提供了三种方式
####用法1
强制转换成UIView，直接运用在Masonry的约束里面，正如较旧的Masonry官方示例中的一样
```objc
[topView makeConstraints:^(MASConstraintMaker *make) {
    // 强制转换
    UIView *topLayoutGuide = (id)self.topLayoutGuide;
    make.top.equalTo(topLayoutGuide.mas_bottom);
    // ...
}]
```
但是这样存在着风险，万一哪天苹果改变了topLayoutGuide和bottomLayoutGuide的实现方法，这么用就Crash了

####用法2
就是直接使用UILayoutSupport定义的length属性<br/>
这个时候就有个地方要特别注意，在运行到viewDidLoad的时候，length的值是0，
因为这个时候界面还没有被绘制，
所以一个解决方法就是在ViewController的updateViewConstraints方法里面去使用length值添加约束。如下：
```objc
- (void)updateViewConstraints {
    [_topView mas_updateConstraints:^(MASConstraintMaker *make) {
        // 直接利用其length属性
        make.top.equalTo(self.view.mas_top).with.offset(self.topLayoutGuide.length);
    }];
    
    [super updateViewConstraints];
}
```
####用法3
在Masonry的新版中，为UIViewController增加了一个新的Category: “MASAdditions”，
增加了`mas_topLayoutGuide`和`mas_bottomLayoutGuide`两个方法，
这样的话，我们就可以优雅的使用topLayoutGuide和bottomLayoutGuide了
```objc
[_topView mas_makeConstraints:^(MASConstraintMaker *make) {
    // 不用强制转换，也不用在updateViewConstraints里面更新了
    make.top.equalTo(self.mas_topLayoutGuide);
    // ...
}];
```

###Case6
Case6主要说明自定义baseline(基线)
```objc
// 自定义的View中
// 返回自定义的baseline的view
- (UIView *)viewForBaselineLayout {
    return _imageView;
}
```

##扩展文章
* [Masonry](https://github.com/ming1016/study/wiki/Masonry)
* [搭建自适应界面](http://www.jianshu.com/p/765dd6eab306)
* [实时显示iOS编写UI代码效果](http://www.jianshu.com/p/2ed5f7444900)
* [Auto Layout 使用心得](http://lvwenhan.com/ios/430.html)