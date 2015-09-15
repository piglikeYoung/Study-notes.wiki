## 2015-08-13

iOS7之后分隔线缩进了15像素，怎么知道是15像素？看下图<br/>
![SeparatorPixel](http://7xl1d6.com1.z0.glb.clouddn.com/Snip20150813_SeparatorPixel.png)

然后如何让它不缩进呢？

##iOS7
```objc
[self.tableView setSeparatorInset:UIEdgeInsetsZero];
```

##iOS8
iOS8之后光是上面的方法就不行了，需要这么做才行
```objc
- (void)viewDidLoad {
    [super viewDidLoad];
    
    /**
     *  分隔线不缩短15像素
     *
     */
    if ([self.tableView respondsToSelector:@selector(setSeparatorInset:)]) {
        [self.tableView setSeparatorInset:UIEdgeInsetsZero];
    }
    
    if ([self.tableView respondsToSelector:@selector(setLayoutMargins:)]) {
        [self.tableView setLayoutMargins:UIEdgeInsetsZero];
    }
}

- (void)tableView:(UITableView *)tableView willDisplayCell:(UITableViewCell *)cell forRowAtIndexPath:(NSIndexPath *)indexPath {
    
    if ([cell respondsToSelector:@selector(setSeparatorInset:)]) {
        
        [cell setSeparatorInset:UIEdgeInsetsZero];
        
    }
    
    if ([cell respondsToSelector:@selector(setLayoutMargins:)]) {
        
        [cell setLayoutMargins:UIEdgeInsetsZero];
        
    }
    
}
```