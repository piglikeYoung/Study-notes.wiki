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
在TableView中使用Autolayout，iOS7和iOS8是不一样的，主要是iOS8推出了新的API。

###iOS7

