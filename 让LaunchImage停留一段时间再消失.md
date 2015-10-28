##前言
启动图(LaunchImage)在引入xcassets之后变得很好管理了。在Xcode6中又推出了LaunchScreen.storyboard，让开发者不需要再添加多个尺寸的启动图片(节省了空间)，只需要一张图片就能搞定启动图片。<br/>
LaunchImage在APP初始化完之后会立即消失并显示APP的界面。

最近遇到了个需求： 希望有个过渡效果并且等到某些设置或者数据加载完之后再消失。恰好看到[里脊串](http://adad184.com/)的一篇文章[Tips:获取APP的Launch Image](http://adad184.com/2015/10/15/tips-access-current-launch-image/)，得出了解决的办法。

##解决方法
方法一：就是在APP的界面上添加一张和启动图片一样的图，用代码就可以对这张图做各种动画效果了。

方法二：使用UIStoryboard加载LaunchScreen.storyboard，拿到LaunchScreen.storyboard的View，添加到当前控制器的View上，使用代码做过渡效果。(`记得在LaunchScreen.storyboard写上storyboardId`)

Demo地址：https://github.com/piglikeYoung/LaunchImageDemo

###方法一
####使用LaunchImage加载启动图片
```objc
- (void) setUpLauchIvWithLaunchImage {
    UIWindow *keyWindow = [[[UIApplication sharedApplication] delegate] window];
    CGSize viewSize = keyWindow.bounds.size;
    NSString *viewOrientation = @"Portrait";    //横屏请设置成 @"Landscape"
    NSString *launchImage = nil;
    
    NSArray* imagesDict = [[[NSBundle mainBundle] infoDictionary] valueForKey:@"UILaunchImages"];
    for (NSDictionary* dict in imagesDict)
    {
        CGSize imageSize = CGSizeFromString(dict[@"UILaunchImageSize"]);
        
        if (CGSizeEqualToSize(imageSize, viewSize) && [viewOrientation isEqualToString:dict[@"UILaunchImageOrientation"]])
        {
            launchImage = dict[@"UILaunchImageName"];
        }
    }
    
    UIImageView *launchView = [[UIImageView alloc] initWithImage:[UIImage imageNamed:launchImage]];
    launchView.frame = self.view.bounds;
    launchView.contentMode = UIViewContentModeScaleAspectFill;
    [self.view addSubview:launchView];
    
    [UIView animateWithDuration:2.0f
                          delay:0.0f
                        options:UIViewAnimationOptionBeginFromCurrentState
                     animations:^{
                         
                         launchView.alpha = 0.0f;
                         launchView.layer.transform = CATransform3DScale(CATransform3DIdentity, 1.2, 1.2, 1);
                         
                     }
                     completion:^(BOOL finished) {
                         
                         [launchView removeFromSuperview];
                         
                     }];
}
```

####使用LaunchScreen.storyboard加载启动图片
```objc
- (void) setUpLauchIvWithLaunchScreen {

    UIImage *launchImage = [UIImage imageNamed:@"ElementStartUpPg"];
    UIImageView *launchView = [[UIImageView alloc] initWithImage:launchImage];
    
    launchView.frame = self.view.bounds;
    launchView.contentMode = UIViewContentModeScaleAspectFill;
    [self.view addSubview:launchView];
    
    [UIView animateWithDuration:2.0f
                          delay:0.0f
                        options:UIViewAnimationOptionBeginFromCurrentState
                     animations:^{
                         
                         launchView.alpha = 0.0f;
                         launchView.layer.transform = CATransform3DScale(CATransform3DIdentity, 1.2, 1.2, 1);
                         
                     }
                     completion:^(BOOL finished) {
                         
                         [launchView removeFromSuperview];
                         
                     }];
}
```

####使用loading的gif加载图片
```objc
- (void) setUpLauchIvWithLaunchScreen2 {
    
    UIImage *launchImage = [UIImage imageNamed:@"wnx00"];
    UIImageView *launchView = [[UIImageView alloc] initWithImage:launchImage];
    launchView.size = launchImage.size;
    launchView.center = self.view.center;
    launchView.contentMode = UIViewContentModeScaleAspectFill;
    launchView.animationImages = self.loadAnimImages;
    launchView.animationRepeatCount = 1;
    launchView.animationDuration = 2.0f;
    [self.view addSubview:launchView];
    
    [UIView animateWithDuration:2.0f
                          delay:launchView.animationDuration
                        options:UIViewAnimationOptionBeginFromCurrentState
                     animations:^{
                         
                         launchView.alpha = 0.0f;
                         launchView.layer.transform = CATransform3DScale(CATransform3DIdentity, 1.2, 1.2, 1);
                         
                     }
                     completion:^(BOOL finished) {
                         
                         [launchView removeFromSuperview];
                         
                     }];
    
    [launchView startAnimating];
}
```

###方法二
```objc
- (void) setUpLauchIvWithLaunchScreen3 {
    
    UIViewController *viewController = [[UIStoryboard storyboardWithName:@"LaunchScreen" bundle:nil] instantiateViewControllerWithIdentifier:@"LaunchScreen"];
    
    UIView *launchView = viewController.view;
    [self.view addSubview:launchView];
    
    [UIView animateWithDuration:2.0f delay:0.0f options:UIViewAnimationOptionBeginFromCurrentState animations:^{
        launchView.alpha = 0.0f;
        launchView.layer.transform = CATransform3DScale(CATransform3DIdentity, 1.3f, 1.3f, 1.0f);
    } completion:^(BOOL finished) {
        [launchView removeFromSuperview];
    }];
}
```

##效果
![QQ启动图片延迟效果](http://7xl1d6.com1.z0.glb.clouddn.com/qqlaunchImage.gif)