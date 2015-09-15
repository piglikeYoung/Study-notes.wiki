## 2015-08-14

最近看到一篇文章[利用长按手势移动Table View Cells](http://www.cocoachina.com/industry/20140326/8050.html)，
是国内大神[破船](http://beyondvincent.com/archives/)翻译的一篇文章，文章里面详细的说明如何利用长按手势移动tableViewCell
不过文章里面只是针对于同一个section里面进行移动，我个人对它进行了点改进，能够在不同的section中移动。如何增加手势以及具体的方发说明
请看原文，我在这只说我修改的部分。

###显示的数组
总数组包含其他三个section数组
```objc
@property (strong, nonatomic) NSMutableArray *objects;/**< 第一个section数组 */

@property (strong, nonatomic) NSMutableArray *otherObjects;/**< 第二个section数组 */

@property (strong, nonatomic) NSMutableArray *anotherObjects;/**< 第三个section数组 */

@property (nonatomic, strong) NSMutableArray *total;/**< 总数组 */
```

###修改后的手势代码
增加了不是同一section的判断
```objc
/**
 *  长按手势触发
 *
 */
- (void)longPressGestureRecognized:(id)sender {
    
    UILongPressGestureRecognizer *longPress = (UILongPressGestureRecognizer *)sender;
    // 手势状态
    UIGestureRecognizerState state = longPress.state;
    
    /**
     *  该方法首先应该获取到在 table view 中长按的位置，然后找出这个位置对应的 cell 的 index。记住：这里获取到的 index path 有可能为 nil(例如，如果用户长按在 table view的section header上)。
     */
    // 转换为tableView坐标的点
    CGPoint location = [longPress locationInView:self.tableView];
    // 获取点所在的indexPath
    NSIndexPath *indexPath = [self.tableView indexPathForRowAtPoint:location];
    
    // 移动的Cell的快照
    static UIView       *snapshot = nil;
    // 没移动前Cell的indexPath
    static NSIndexPath  *sourceIndexPath = nil;
    
    switch (state) {
        // 开始移动
        case UIGestureRecognizerStateBegan: {
            if (indexPath) {
                sourceIndexPath = indexPath;
                
                UITableViewCell *cell = [self.tableView cellForRowAtIndexPath:indexPath];
                
                // 创建移动Cell的快照
                snapshot = [self customSnapshoFromView:cell];
                
                // Add the snapshot as subview, centered at cell's center...
                // 添加快照到tableView上，和移动的Cell的中心X一致
                __block CGPoint center = cell.center;
                snapshot.center = center;
                snapshot.alpha = 0.0;
                [self.tableView addSubview:snapshot];
                [UIView animateWithDuration:0.25 animations:^{
                    
                    // 将它的Y坐标偏移量与手势的位置的Y轴对齐
                    center.y = location.y;
                    snapshot.center = center;
                    snapshot.transform = CGAffineTransformMakeScale(1.05, 1.05);
                    snapshot.alpha = 0.98;
                    cell.alpha = 0.0;
                    
                } completion:^(BOOL finished) {
                    
                    cell.hidden = YES;
                    
                }];
            }
            break;
        }
        
        // 当位置改变
        /**
         *  此时需要移动 snapshot view(只需要设置它的 Y 轴偏移量即可)。如果手势移动的距离对应到另外一个 index path，就需要告诉 table view，让其移动 rows。同时，你需要对 data source 进行更新
         */
        case UIGestureRecognizerStateChanged: {
            CGPoint center = snapshot.center;
            center.y = location.y;
            snapshot.center = center;
            
            // 判断Cell移动的位置是否改变
            if (indexPath && ![indexPath isEqual:sourceIndexPath]) {
                // 下面做了分组时候的处理
                
                // 在不同的section中移动
                if (indexPath.section != sourceIndexPath.section) {
                    // 取出对应数组的对象
                    id obj = self.total[sourceIndexPath.section][sourceIndexPath.row];
                    // 原数组移除对象
                    [self.total[sourceIndexPath.section] removeObject:obj];
                    // 要进入的数组添加对象到指定位置
                    [self.total[indexPath.section] insertObject:obj atIndex:indexPath.row];
                    
                }
                // 在同一section移动
                else {
                    // 改变数组中数据的位置
                    [self.total[indexPath.section] exchangeObjectAtIndex:indexPath.row withObjectAtIndex:sourceIndexPath.row];
                }
                
                // 改变tableView中Cell的位置
                [self.tableView moveRowAtIndexPath:sourceIndexPath toIndexPath:indexPath];
                
                // 移动完成改变原indexPath
                sourceIndexPath = indexPath;
                
            }
            break;
        }
            
        /**
         *  当手势结束或者取消时，table view 和 data source 都是最新的。你所需要做的事情就是将 snapshot view 从 table view 中移除，并把 cell 的背景色还原为白色。
         */
        default: {
            // Clean up.
            UITableViewCell *cell = [self.tableView cellForRowAtIndexPath:sourceIndexPath];
            cell.hidden = NO;
            cell.alpha = 0.0;
            
            [UIView animateWithDuration:0.25 animations:^{
                
                snapshot.center = cell.center;
                snapshot.transform = CGAffineTransformIdentity;
                snapshot.alpha = 0.0;
                cell.alpha = 1.0;
                
            } completion:^(BOOL finished) {
                
                sourceIndexPath = nil;
                [snapshot removeFromSuperview];
                snapshot = nil;
                // 刷新tableView
                [self.tableView reloadData];
            }];
            
            break;
        }
    }
}
```

##提醒
UITableView和UIColletionView大部分都是相通的，你可以利用上面的方法给UIColletionView增加长按移动Item，类似于支付宝的Item移动效果
就轻松实现了，Demo我就暂时不提供了。