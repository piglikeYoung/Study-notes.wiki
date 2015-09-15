## 2015-08-11
有时候需要对图片进行截取，只显示一部分，就是截取UIImage指定大小区域。

##UIImage+Extension.h
```Objective-C
typedef NS_ENUM(NSInteger, JHCaptureImageStyle){
    JHCaptureImageStyleRight               =0,      // 右半部分
    JHCaptureImageStyleCenter              =1,      // 中间部分
    JHCaptureImageStyleLeft                =2,      // 左半部分
    JHCaptureImageStyleRightOneOfThird     =3,      // 右侧三分之一部分
    JHCaptureImageStyleCenterOneOfThird    =4,      // 中间三分之一部分
    JHCaptureImageStyleLeftOneOfThird      =5,      // 左侧三分之一部分
    JHCaptureImageStyleRightQuarter        =6,      // 右侧四分之一部分
    JHCaptureImageStyleCenterRightQuarter  =7,      // 中间右侧四分之一部分
    JHCaptureImageStyleCenterLeftQuarter   =8,      // 中间左侧四分之一部分
    JHCaptureImageStyleLeftQuarter         =9,      // 左侧四分之一部分
};
```
截取图片类方法
```Objective-C
/**
 *  根据默认样式截取图片的位置
 */
+ (UIImage *)captureWithStyle:(JHCaptureImageStyle)style Image:(NSString *)name;


/**
 *  自定义截取图片的位置
 */
+ (UIImage *)captureWithRect:(CGRect)rect Image:(NSString *)name;
```

##UIImage+Extension.m
```Objective-C
+ (UIImage *)captureWithStyle:(JHCaptureImageStyle)style Image:(NSString *)name {
    UIImage *image = [UIImage imageNamed:name];
    CGRect rect;
    switch (style) {
        case JHCaptureImageStyleLeft:
            rect = CGRectMake(0, 0, image.size.width/2, image.size.height);
            break;
        case JHCaptureImageStyleCenter:
            rect = CGRectMake(image.size.width/4, 0, image.size.width/2, image.size.height);
            break;
        case JHCaptureImageStyleRight:
            rect = CGRectMake(image.size.width/2, 0, image.size.width/2, image.size.height);
            break;
        case JHCaptureImageStyleLeftOneOfThird:
            rect = CGRectMake(0, 0, image.size.width/3, image.size.height);
            break;
        case JHCaptureImageStyleCenterOneOfThird:
            rect = CGRectMake(image.size.width/3, 0, image.size.width/3, image.size.height);
            break;
        case JHCaptureImageStyleRightOneOfThird:
            rect = CGRectMake(image.size.width/3*2, 0, image.size.width/3, image.size.height);
            break;
        case JHCaptureImageStyleLeftQuarter:
            rect = CGRectMake(0, 0, image.size.width/4, image.size.height);
            break;
        case JHCaptureImageStyleCenterLeftQuarter:
            rect = CGRectMake(image.size.width/4, 0, image.size.width/4, image.size.height);
            break;
        case JHCaptureImageStyleCenterRightQuarter:
            rect = CGRectMake(image.size.width/4*2, 0, image.size.width/4, image.size.height);
            break;
        case JHCaptureImageStyleRightQuarter:
            rect = CGRectMake(image.size.width/4*3, 0, image.size.width/4, image.size.height);
            break;
        default:
            break;
    }
    CGImageRef imagePartRef = CGImageCreateWithImageInRect(image.CGImage, rect);
    image = [UIImage imageWithCGImage:imagePartRef];
    CGImageRelease(imagePartRef);
    return image;
}

+ (UIImage *)captureWithRect:(CGRect)rect Image:(NSString *)name {
    UIImage *image = [UIImage imageNamed:name];
    CGImageRef imagePartRef = CGImageCreateWithImageInRect(image.CGImage, rect);
    image = [UIImage imageWithCGImage:imagePartRef];
    CGImageRelease(imagePartRef);
    return image;
    
}
```
