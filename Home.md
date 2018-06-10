### 1. 定义一个Category 
通过查阅iOS框架文档的`Responder chain`部分，我们发现在整个事件响应传递中，UIWindown这个类非常适合用来接收摇动事件。

```
#import <UIKit/UIKit.h>

@interface UIWindow (ShakeFeedback)

@end
```

### 2. 实现手机摇动事件捕捉

```
@implementation UIWindow (ShakeFeedback)
- (BOOL)canBecomeFirstResponder {
    return YES;
}

#pragma mark - 摇一摇动作处理
- (void)motionEnded:(UIEventSubtype)motion withEvent:(UIEvent *)event {
    if (event.subtype == UIEventSubtypeMotionShake) {
        // 摇动结束 执行反馈逻辑
    }  
}
@end
```

### 3. 对当前视图进行截图

```
-(UIImage *)screenshot {

    UIView * view = [[UIApplication sharedApplication].windows firstObject];

    // view frame为empty 降级
    if (CGRectIsEmpty(view.frame)) {
        return nil;
    }

    //绘图

    //第一个参数表示区域大小。第二个参数表示是否是非透明的。如果需要显示半透明效果，需要传NO，否则传YES。第三个参数就是屏幕密度了。
    UIGraphicsBeginImageContextWithOptions(view.frame.size, NO, [UIScreen mainScreen].scale);

    //渲染
    [view drawViewHierarchyInRect:view.bounds afterScreenUpdates:NO];

    //生产图片
    UIImage *image = UIGraphicsGetImageFromCurrentImageContext();

    UIGraphicsEndImageContext();

    return image;
}
```

### 4. 通过Bugly框架上传自定义error数据实现环境快照

```
- (void)postEnvironmentalSnapshot {
    [Bugly reportError:[NSError new]];
}
```

### 5. 打通原生IM反馈
```

```

