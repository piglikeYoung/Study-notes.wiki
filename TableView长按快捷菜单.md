## 2015-08-13
类似于这样的效果
![tableViewShowMenuPic](http://7xl1d6.com1.z0.glb.clouddn.com/Snip20150813_tableViewShowMenu.png)

###允许出现Menu菜单
```objc
-(BOOL)tableView:(UITableView *)tableView shouldShowMenuForRowAtIndexPath:(NSIndexPath *)indexPath{
    return  YES;
}
```

###Menu菜单可以出现的菜单选项
```objc
-(BOOL)tableView:(UITableView *)tableView canPerformAction:(SEL)action forRowAtIndexPath:(NSIndexPath *)indexPath withSender:(id)sender {
    
   return YES;  // 全部显示
    
    // 只显示 copy
//    if (action == @selector(cut:)){
//        return NO;
//        
//    }  else if(action == @selector(copy:)){
//        return YES;
//        
//    } else if(action == @selector(paste:)){
//        return NO;
//        
//    } else if(action == @selector(select:)){
//        return NO;
//        
//    } else if(action == @selector(selectAll:)){
//        return NO;    
//        
//    } else  {
//        return [super canPerformAction:action withSender:sender];    
//        
//    }  
}
```

###点击菜单触发方法
```objc
-(void)tableView:(UITableView *)tableView performAction:(SEL)action forRowAtIndexPath:(NSIndexPath *)indexPath withSender:(id)sender {
    
    if (action ==@selector(copy:)) {
        JHLog(@"copy");
    } else if (action ==@selector(cut:)) {
        JHLog(@"cut");
    } else if (action ==@selector(paste:)) {
        JHLog(@"paste");
    }
}
```