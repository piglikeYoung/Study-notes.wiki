## 2015-08-13

###点击系统自带详情按钮触发事件
TableViewCell的accessoryType目前有
```objc
  UITableViewCellAccessoryNone,                   // 默认，什么都没有
  UITableViewCellAccessoryDisclosureIndicator,    // 向右箭头
  UITableViewCellAccessoryDetailDisclosureButton, // 详情按钮+向右箭头
  UITableViewCellAccessoryCheckmark,              // 打钩
  UITableViewCellAccessoryDetailButton            // 详情按钮 iOS7之后推出
```

TableViewCell点击了会触发
```objc
-(void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath
```

但是当`accessoryType`是`UITableViewCellAccessoryDetailDisclosureButton`和`UITableViewCellAccessoryDetailButton`的时候会触发不同的方法(虽然大多数的应用都是自己定义的button)
```objc
/**
 *  点击TableView详情按钮会触发的方法
 *
 */
-(void)tableView:(UITableView *)tableView accessoryButtonTappedForRowWithIndexPath:(NSIndexPath *)indexPath {
    
    NSString *titileString = [[[tableView cellForRowAtIndexPath:indexPath] textLabel] text];
    UIAlertView *alert = [[ UIAlertView alloc]initWithTitle:@"提示" message:titileString delegate:self    cancelButtonTitle:@"OK"otherButtonTitles: nil];
    [alert show];
}
```

##点击自定义的按钮触发事件
TableViewCell的accessoryView是自定义button
```objc
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    
    static NSString *identifier = @"cellIdentifier";
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:identifier];
    if (!cell) {
        cell = [[UITableViewCell alloc] initWithStyle:UITableViewCellStyleDefault reuseIdentifier:identifier];
        
        /**
         *  自定义btn作为accessoryView
         */
        UIButton *mybutton = [UIButton buttonWithType:UIButtonTypeRoundedRect];
        mybutton.frame = CGRectMake(0, 0, 100, 25);
        [mybutton setTitle:@"myButton" forState:UIControlStateNormal];
        [mybutton addTarget:self action:@selector(myBtnClick:event:) forControlEvents:UIControlEventTouchUpInside];
        cell.accessoryView = mybutton;
    }
    
    cell.textLabel.text = [NSString stringWithFormat:@"cell----%zd----%zd", indexPath.section, indexPath.row];
    
    return cell;
}

-(void)myBtnClick:(id)sender event:(id)event {
    NSSet *touches = [event allTouches];   // 把触摸的事件放到集合里
    
    UITouch *touch = [touches anyObject];   // 把事件放到触摸的对象了
    
    //把触发的这个点转成TableView二维坐标
    CGPoint currentTouchPosition = [touch locationInView:self.tableView];
    
    //匹配坐标点
    NSIndexPath *indexPath = [self.tableView indexPathForRowAtPoint:currentTouchPosition];
    
    if(indexPath){
        // 调用TableView的详情按钮点击方法
        [self tableView:self.tableView accessoryButtonTappedForRowWithIndexPath:indexPath];
    }
}
```

###如果想要某个Cell不触发事件
```objc
/**
 *  让点击的cell没有反应
 *
 */
-(NSIndexPath *)tableView:(UITableView *)tableView willSelectRowAtIndexPath:(NSIndexPath *)indexPath{
    
    //我让第一个cell 点击的时候没有反应
    if (indexPath.row ==0) {
        return nil;
    }
    return indexPath;
}
``` 

###获取点击cell在父类View的位置
```objc
-(void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath{
    //这个表示选中的那个cell上的数据
    NSString *titileString = [[[tableView cellForRowAtIndexPath:indexPath] textLabel] text];
    
    UIAlertView *alert = [[UIAlertView alloc]initWithTitle:@"提示"message:titileString delegate:self cancelButtonTitle:@"OK"otherButtonTitles:nil];
    [alert show];
    
    // 把点击的tableViewCell的rect转换为父类View的rect，就可以获取点击cell在父类View的位置
    CGRect popoverRect = [tableView convertRect:[tableView rectForRowAtIndexPath:indexPath] toView:[tableView superview]];
    
    JHLog(@"%@", NSStringFromCGRect(popoverRect));
}
``` 
