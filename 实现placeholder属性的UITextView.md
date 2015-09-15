## 2015-08-11
UITextField有个placeholder属性，placeholder可以很方便引导用户输入。但是UITextView却没有placeholder属性。<br/>
所以我自己实现了一个带placeholder属性的UITextView。

##创建JHTextView继承自UITextView
对外暴露两个属性
```Objective-C
@property (nonatomic, copy) NSString *placehoder;// 未输入文字前显示的内容
@property (nonatomic, strong) UIColor *placehoderColor;// 未输入文字前显示的内容的字体颜色
```

##JHTextView.m
#####这里显示placehoder的控件是UILable
```Objective-C
@property (weak , nonatomic) UILabel *placehoderLabel;
```

#####在init方法里面创建placehoderLabel，并且设置通知，当textView的内容改变时发出通知
```Objective-C
- (instancetype)initWithFrame:(CGRect)frame
{
    self = [super initWithFrame:frame];
    if (self) {
        self.backgroundColor = [UIColor clearColor];
        
        // 添加一个显示提醒文字的label（显示占位文字的label）
        UILabel *placehoderLabel = [[UILabel alloc] init];
        placehoderLabel.numberOfLines = 0;
        placehoderLabel.backgroundColor = [UIColor clearColor];
        [self addSubview:placehoderLabel];
        self.placehoderLabel = placehoderLabel;
        
        // 设置默认的占位文字颜色
        self.placehoderColor = [UIColor lightGrayColor];
        
        // 设置默认的字体
        self.font = [UIFont systemFontOfSize:14];
        
        // 当用户通过键盘修改了self的文字，self就会自动发出一个UITextViewTextDidChangeNotification通知
        // 一旦发出上面的通知，就会调用self的textDidChange方法
        [[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(textDidChange) name:UITextViewTextDidChangeNotification object:self];
    }
    
    return self;
}

#pragma mark - 监听文字改变
- (void)textDidChange
{
    // text属性：只包括普通的文本字符串
    // attributedText：包括了显示在textView里面的所有内容（表情、text）
    self.placehoderLabel.hidden = self.hasText;
}

- (void)dealloc
{
    [[NSNotificationCenter defaultCenter] removeObserver:self];
}
```

#####layoutSubviews方法，让placehoderLabel正常显示
```Objective-C
- (void)layoutSubviews
{
    [super layoutSubviews];
    self.placehoderLabel.y = 8;
    self.placehoderLabel.x = 5;
    self.placehoderLabel.width = self.width - 2 * self.placehoderLabel.x;
    
    // 根据文字计算Label的高度
    CGSize maxSize = CGSizeMake(self.placehoderLabel.width, MAXFLOAT);
    CGSize placehoderSize = [self.placehoder sizeWithFont:self.placehoderLabel.font maxSize:maxSize];
    self.placehoderLabel.height = placehoderSize.height;
}
```

##使用
```Objective-C
#import "JHTextView.h"

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.view.backgroundColor = JHGlobalBg;
    
    JHTextView *textView = [[JHTextView alloc] initWithFrame:CGRectMake(100, 100, 200, 200)];
    textView.placehoder = @"请输入内容。。。。。";
    textView.placehoderColor = [UIColor blueColor];
    textView.backgroundColor = [UIColor whiteColor];
    
    [self.view addSubview:textView];
}
```

##总结
至此自定义带placehoder的textView大致完成，在Demo中还有涉及到富文本等细节，详情请看Demo