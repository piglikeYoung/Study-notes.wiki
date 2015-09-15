##2015-08-11
##UIDatePicker
UIDatePicker是时间选择器，可以用它来选择时间，避免用户手动输入时间，造成时间的格式不统一。
效果如下:
![DatePick Demopic](http://7xl1d6.com1.z0.glb.clouddn.com/Snip20150811_datePick2.png)

###创建datePick
```Objective-C
// 1.创建时间选择器
UIDatePicker *datePicker = [[UIDatePicker alloc] init];
// 设置只显示日期
datePicker.datePickerMode = UIDatePickerModeDate;
// 设置日期为中文
datePicker.locale = [[NSLocale alloc] initWithLocaleIdentifier:@"zh_CN"];
//datePicker.frame = CGRectMake(0, 44, 320, 162);
[datePicker addTarget:self action:@selector(choseDate:) forControlEvents:UIControlEventValueChanged];
self.textField.inputView = datePicker;
```

###给datePick创建工具条
```Objective-C
// 2.创建工具条
UIToolbar *toolbar = [[UIToolbar alloc] init];
toolbar.frame = CGRectMake(0, 0, 320, 44);
    
// 2.1给工具条添加按钮
UIBarButtonItem *item0 = [[UIBarButtonItem alloc]initWithTitle:@"上一个" style:UIBarButtonItemStylePlain target:self action:@selector(previousBtnClick)];
    
UIBarButtonItem *item1 = [[UIBarButtonItem alloc]initWithTitle:@"下一个" style:UIBarButtonItemStylePlain target:self action:@selector(nextBtnClick)];
    
UIBarButtonItem *item2 = [[UIBarButtonItem alloc]initWithTitle:@"完成" style:UIBarButtonItemStylePlain target:self action:@selector(DoneBtnClick)];
    
UIBarButtonItem *item3 = [[UIBarButtonItem alloc]initWithBarButtonSystemItem:UIBarButtonSystemItemFlexibleSpace target:nil action:nil];
    
toolbar.items = @[item0,item1,item3,item2];
    
// 设置文本输入框键盘的辅助视图
self.textField.inputAccessoryView = toolbar;
```
完整代码请看Demo

##UIPickView
UIPickView也是选择器，能够选择特定的内容，比如省份，城市等等。
![flagPick Demopic](http://7xl1d6.com1.z0.glb.clouddn.com/Snip20150811_flagPick.png)
![cityPick Demopic](http://7xl1d6.com1.z0.glb.clouddn.com/Snip20150811_cityPick.png)
![menuPick Demopic](http://7xl1d6.com1.z0.glb.clouddn.com/Snip20150811_menuPick.png)

以上三个例子分别是无关联单选择，有关联选择，无关联多选择<br/>
由于代码众多，详细请看Demo，注释很清楚


Demo地址：https://github.com/piglikeYoung/DatePick_PickViewDemo
