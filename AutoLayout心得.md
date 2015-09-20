## 2015-09-19

AutoLayout一直在用，但是用到的只是比较粗浅的东西，并没有系统的总结它的使用经验，这段时间看了不少文章，是时候总结一下了。

## sizeThatFits & sizeToFit
先介绍一下这两个方法，这两个是UIView的方法，下面是苹果文章的描述
```objc
- (CGSize)sizeThatFits:(CGSize)size;     // return 'best' size to fit given size. does not actually resize view. Default is return existing view size
- (void)sizeToFit;                       // calls sizeThatFits: with current view bounds and changes bounds size.

// sizeThatFits：根据给定的size计算View的最佳size，但不实际调整视图。
// sizeToFit：调用sizeThatFits方法，计算View的最佳size，并且调整视图
```
####例子
```objc
- (void)viewDidLoad  
{  
    [super viewDidLoad];  
    UIView *view = [[UIView alloc] initWithFrame:CGRectMake(100, 100, 200, 100)];  
    view.backgroundColor = [UIColor yellowColor];  
    UILabel *label = [[UILabel alloc] initWithFrame:CGRectMake(5, 5, 0, 0)];  
    [label setFont:[UIFont systemFontOfSize:20]];  
    label.text = @"hello wdszgrf";  
    CGSize sizeThatFits = [label sizeThatFits:CGSizeZero];  
    NSLog(@"---- %f  %f ----", sizeThatFits.width, sizeThatFits.height);     
    // output:  ---- 117.000000  24.000000 ----  
  
    NSLog(@"**** %f  %f ****", label.frame.size.width, label.frame.size.height);     
    // output:  **** 0.000000  0.000000 **** 说明sizeThatSize并没有改变原始label的大小  
   
    [label sizeToFit];  // 这样搞就直接改变了这个label的宽和高，使它根据字符串的大小做合适的改变  
    [label setCenter:CGPointMake(80, 50)];  
    NSLog(@"==== %f %f ====", label.frame.size.width, label.frame.size.height);       
    // output:   ==== 117.000000 24.000000 ====   
  
    [view addSubview:label];  
    [self.view addSubview:view];  
} 
```

## TableView使用Autolayout
在TableView中使用Autolayout，iOS7和iOS8是不一样的。

###iOS7
iOS7有个新的API预估TableViewCell的高度，只是个大概的值
```objc
self.tableView.estimatedRowHeight = 70.0; // 设置为一个接近“平均”行高的值
```
iOS7需要自己手动计算Cell的高度，所以需要在TableView的heightForRowAtIndexPath方法里面计算
```objc
- (CGFloat)tableView:(UITableView *)tableView heightForRowAtIndexPath:(NSIndexPath *)indexPath {
    static JHTableViewCell *templateCell;

    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        // 创建模板，模板只需要一个，不需要重复创建
        templateCell = [tableView dequeueReusableCellWithIdentifier:NSStringFromClass([JHTableViewCell class])];
    });
    
    // 获取对应的数据
    JHCellEntity *dataEntity = self.data[indexPath.row];
    
    // 判断高度是否已经计算过
    if (dataEntity.cellHeight <= 0) {
        
        // 填充数据，这里只是拿模板计算cell的高度，并没有返回cell，所以还要在cellForRowAtIndexPath方法中对cell赋值
        [templateCell setupData:dataEntity];
        
        dataEntity.cellHeight = [templateCell.contentView systemLayoutSizeFittingSize:UILayoutFittingCompressedSize].height;
//        NSLog(@"Calculate height: %ld", (long) dataEntity.cellHeight);
    } else {
//        NSLog(@"Get cache %ld", (long) indexPath.row);
    }
    
    // 由于分割线，所以contentView的高度要加上一个像素。
    return dataEntity.cellHeight + 1;
}
```
上面的代码中，计算出来的Cell高度缓存到了Model中，复用Model的时候不需要再次计算，直接获取缓存的Cell高度


###iOS8
在iOS8上，苹果将许多在iOS8之前比较难实现的东西都内置实现了。为了让cell实现self-sizing的机制，必须先将tableView的rowHeight属性设置为常量UITableViewAutomaticDimension。然后，只需将tableView的estimatedRowHeight属性设置为非零值即可开启行高估算功能，例如：
```objc
self.tableView.estimatedRowHeight = 70.0; // 设置为一个接近“平均”行高的值
self.tableView.rowHeight = UITableViewAutomaticDimension;
```
在heightForRowAtIndexPath方法里：
```objc
- (CGFloat)tableView:(UITableView *)tableView heightForRowAtIndexPath:(NSIndexPath *)indexPath {
    // iOS 8 的Self-sizing特性，只需要返回这个
    return UITableViewAutomaticDimension;
}
```

###关于行高估算
一般来说，行高估算值不需要太精确——它只是被用来修正tableView中滚动条的大小的，当你在屏幕上滑动cell的时候，即便估算值不准确，tableView还是能很好地调节滚动条。将tableView的estimatedRowHeight属性设置成（在viewDidLoad或类似的方法中）一个接近于“平均”行高的常量值即可。只有行高变化很极端的时候（比如相差一个数量级），才会在滚动时产生滚动条“跳跃”的现象。这个时候，你才应当实现tableView:estimatedHeightForRowAtIndexPath:方法，为每一行返回一个更精确的估算值。

###关于Cell中多行label的设置
UILabel使用Autolayout需要设置它的preferredMaxLayoutWidth属性，多行时必须设置这个值，否则系统无法决定Label的宽度。例如：
```objc
// 自动布局Cell的最大宽度=屏幕的宽度-头像width44-文字左间距8-文字右间距8
CGFloat preferredMaxWidth = [UIScreen mainScreen].bounds.size.width - 44 - 8 - 8;
contentLabel.numberOfLines = 0;
contentLabel.preferredMaxLayoutWidth = preferredMaxWidth; // 多行时必须设置
```

##最后
点击[TableViewAutoLayoutDemo](https://github.com/piglikeYoung/TableViewAutoLayoutDemo)可下载代码