## 2015-08-13

###TableView编辑模式分为3种状态：
```objc
/** 存放每一个控制器的全屏截图 */
typedef NS_ENUM(NSInteger, UITableViewCellEditingStyle) {
    UITableViewCellEditingStyleNone, // 不可编辑
    UITableViewCellEditingStyleDelete, // 删除
    UITableViewCellEditingStyleInsert // 添加
};
```

###切换tabview的模式
```objc
// 切换tabview的模式
[self.tableView setEditing:!self.tableView.editing animated:YES];
```

###必须是可编辑模式(默认是开启的)
```objc
- (BOOL)tableView:(UITableView *)tableView canEditRowAtIndexPath:(NSIndexPath *)indexPath {
    return YES;
}
```
###添加与删除Cell代码
```objc
// 只在在tableview的编辑模式下才有添加
// 只要实现代理方法, 手指在cell上面滑动的时候就自动实现了删除按钮
// commitEditingStyle: 传入提交的编辑操作(删除/添加)
// forRowAtIndexPath: 当前正在编辑的行
-(void)tableView:(UITableView *)tableView commitEditingStyle:(UITableViewCellEditingStyle)editingStyle forRowAtIndexPath:(NSIndexPath *)indexPath {
    if (UITableViewCellEditingStyleDelete == editingStyle) {
        // 1.修改数据
        [self.arrayValue removeObjectAtIndex:indexPath.row];
        
        // 该方法用于删除tableview上指定行的cell
        // 注意:使用该方法的时候,模型中删除的数据的条数必须和deleteRowsAtIndexPaths方法中删除的条数一致,否则会报错
        // 简而言之,就删除的数据必须和删除的cell保持一致
        [self.tableView deleteRowsAtIndexPaths:@[indexPath] withRowAnimation:UITableViewRowAnimationMiddle];
        
    } else if (UITableViewCellEditingStyleInsert == editingStyle) {
        // 添加一条数据
        [self.arrayValue insertObject:[NSString stringWithFormat:@"%@", @"增加的Cell"] atIndex:indexPath.row + 1];

        NSIndexPath *path = [NSIndexPath indexPathForRow:indexPath.row + 1 inSection:0];
        // 注意点:数组中插入的条数必须和tableview界面上插入的cell条一致
        // 否则程序会报错
        [self.tableView insertRowsAtIndexPaths:@[path] withRowAnimation:UITableViewRowAnimationBottom];
    }
}

/*改变删除按钮的title*/
-(NSString *)tableView:(UITableView *)tableView titleForDeleteConfirmationButtonForRowAtIndexPath:(NSIndexPath *)indexPath {
    return @"哈哈";
}

// 用于告诉系统开启的编辑模式是什么模式
-(UITableViewCellEditingStyle)tableView:(UITableView *)tableView editingStyleForRowAtIndexPath:(NSIndexPath *)indexPath {
    if (indexPath.row % 2 == 0) {
        // 偶数，添加
        return UITableViewCellEditingStyleInsert;
    } else {
        // 奇数，删除
        return UITableViewCellEditingStyleDelete;
    }
}
```

##制作一个可以滑动操作的 Table View Cell
![cellswipe](https://camo.githubusercontent.com/cb3869ea693067a5c68866740eaec809e6ff9336/687474703a2f2f63646e342e72617977656e6465726c6963682e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031342f30312f494d475f333734332d313830783332302e706e67)<br/>
类似于上图的可滑动cell，详细添加步骤可以到 http://blog.jobbole.com/67272/ 详细了解<br/>
现在好消息是iOS8之后苹果已经开放给开发者，再也不用这么使用蛋疼的方式添加滑动操作<br/>
在后面的博文中将会介绍如何使用苹果原生的滑动操作，敬请期待！ 