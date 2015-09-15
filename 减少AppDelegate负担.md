## 2015-08-27
我想每个做iOS开发的都会碰到集成这个分享，那个推送，各种集成都要放到AppDelegate中，在didFinishLaunch增加了多少行这样的代码。
这些集成使得AppDelegate代码量猛增，看起来很臃肿。最近看了篇博文写到如何给AppDelegate减少代码<br/>

作者：[南栀倾寒](http://www.jianshu.com/users/cc1e4faec5f7/latest_articles)<br/>
文章：[《寒哥教你学iOS - 经验漫谈》](http://www.jianshu.com/p/cb54054d3add?utm_campaign=hugo&utm_medium=reader_share&utm_content=note)

##简要说明
在文章中说道把这些集成方法都集中到一个自定义类ThirdPartService的load方法里面，因为load方法会在类初始化加载的时候调用，即只要一运行程序，就会调用
load方法，等同于在AppDelegate的didFinishLaunch中增加代码，也就把推送，分享集成到APP中。<br/>

文章还提到了runtime，利用runtime实现了每个控制都增加友盟的页面统计的代码，
完全不用抽取父类，不用管控制器继承自UIViewController ，UITableViewController，UICollectionViewContrller，还是UINavigationController等等
都可以添加页面统计的代码。<br/>
你只需要创建一个Viewcontroller的分类
```Objective-C
#import "UIViewController+AOP.h"
#import <objc/runtime.h>
#import "MobClick.h"
 @implementation UIViewController (AOP)

 + (void)load {
   static dispatch_once_t onceToken;
  dispatch_once(&onceToken, ^{
    Class class = [self class];
    // When swizzling a class method, use the following:
    // Class class = object_getClass((id)self);
    swizzleMethod(class, @selector(viewDidLoad), @selector(aop_viewDidLoad));
    swizzleMethod(class, @selector(viewDidAppear:), @selector(aop_viewDidAppear:));
    swizzleMethod(class, @selector(viewWillAppear:), @selector(aop_viewWillAppear:));
    swizzleMethod(class, @selector(viewWillDisappear:), @selector(aop_viewWillDisappear:));
});
}

 void swizzleMethod(Class class, SEL originalSelector, SEL swizzledSelector)   {
Method originalMethod = class_getInstanceMethod(class, originalSelector);
Method swizzledMethod = class_getInstanceMethod(class, swizzledSelector);
BOOL didAddMethod =
class_addMethod(class,
                originalSelector,
                method_getImplementation(swizzledMethod),
                method_getTypeEncoding(swizzledMethod));

if (didAddMethod) {
    class_replaceMethod(class,
                        swizzledSelector,
                        method_getImplementation(originalMethod),
                        method_getTypeEncoding(originalMethod));
} else {
    method_exchangeImplementations(originalMethod, swizzledMethod);
}
 }
 - (void)aop_viewDidAppear:(BOOL)animated {
[self aop_viewDidAppear:animated];


}

 -(void)aop_viewWillAppear:(BOOL)animated {
[self aop_viewWillAppear:animated];

#ifndef DEBUG
   [MobClick beginLogPageView:NSStringFromClass([self class])];
#endif
}
 -(void)aop_viewWillDisappear:(BOOL)animated {
    [self aop_viewWillDisappear:animated];
#ifndef DEBUG

    [MobClick endLogPageView:NSStringFromClass([self class])];
#endif
}
 - (void)aop_viewDidLoad {
[self aop_viewDidLoad];

if ([self isKindOfClass:[UINavigationController class]]) {
    UINavigationController *nav = (UINavigationController *)self;
    nav.navigationBar.translucent = NO;
    nav.navigationBar.barTintColor = GLOBAL_NAVIGATION_BAR_TIN_COLOR;
    nav.navigationBar.tintColor = [UIColor whiteColor];
    NSDictionary *titleAtt = @{NSForegroundColorAttributeName:[UIColor whiteColor]};
    [[UINavigationBar appearance] setTitleTextAttributes:titleAtt];
    [[UIBarButtonItem appearance]
     setBackButtonTitlePositionAdjustment:UIOffsetMake(0, -60)
     forBarMetrics:UIBarMetricsDefault];
}

//    self.view.backgroundColor = [UIColor whiteColor];
self.navigationController.interactivePopGestureRecognizer.delegate = (id<UIGestureRecognizerDelegate>)self;
 }
 @end
```

###Method swizzling
分类使用到了runtime的Method swizzling，方法转换，这个东西比较深奥。<br/>
可以参考文章：[《南峰子的技术博客runtime系列》](http://southpeak.github.io/blog/2014/10/25/objective-c-runtime-yun-xing-shi-zhi-lei-yu-dui-xiang/)