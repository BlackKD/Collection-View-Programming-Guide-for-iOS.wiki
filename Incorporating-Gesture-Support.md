# 合并的手势支持
您可以添加更多的交互性集合视图通过使用手势识别器。添加一个手势识别器集合视图,并使用它来触发这些手势发生时的行为。集合视图,可能有两种类型的行动,你可能想要实现:

* 你想要触发改变集合视图的布局信息。
* 你想直接操纵单元和视图。

你应该把你的手势识别器来集合视图本身，不会到一个特定的单元或视图。UIScrollView UICollectionView类是一个后代,所以将你的手势识别器的集合视图不太可能干扰其他必须跟踪的手势。此外,由于集合视图可以访问你的数据源和布局对象,你还可以访问所有你需要的信息来操纵单元和适当的视图。

### 使用手势识别器修改布局信息
一个手势识别器提供了一种简单的方法来动态地修改布局参数。例如,您可能使用一个缩放手势识别器改变间距项目自定义布局。配置这样一个手势识别器的过程相对简单。　　　　

* 创建手势识别器。　　
* 把手势识别器集合视图关联起来。　　
* 使用手势识别器的处理器方法更新布局参数和布局对象无效。

您创建一个手势识别器使用相同的分配/初始化过程,使用所有对象。在初始化期间,您指定目标对象和动作方法调用动作时触发。然后调用集合视图的addGestureRecognizer:方法附加到视图。大部分的实际工作中发生在初始化时您所指定的操作方法。　　　　

清单4显示了一个示例的操作方法,称为缩放手势识别器附加到一个集合视图。在这个例子中,压力数据用来改变单元之间的距离在一个自定义的布局。布局对象实现自定义updateSpreadDistance方法,验证新的距离值并将其存储在布局过程中使用。然后动作方法无效的布局和部队的位置更新项目基于新值。

`- (void)handlePinchGesture:(UIPinchGestureRecognizer *)sender {
    if ([sender numberOfTouches] != 2)
        return;
 
   // Get the pinch points.
   CGPoint p1 = [sender locationOfTouch:0 inView:[self collectionView]];
   CGPoint p2 = [sender locationOfTouch:1 inView:[self collectionView]];
 
   // Compute the new spread distance.
    CGFloat xd = p1.x - p2.x;
    CGFloat yd = p1.y - p2.y;
    CGFloat distance = sqrt(xd*xd + yd*yd);
 
   // Update the custom layout parameter and invalidate.
   MyCustomLayout* myLayout = (MyCustomLayout*)[[self collectionView] collectionViewLayout];
   [myLayout updateSpreadDistance:distance];
   [myLayout invalidateLayout];
}`

关于创建手势识别器的更多信息,学习他们的视图,看[Event Handling Guide for iOS.](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40009541)

### 使用默认的动作行为
UICollectionView类强调和选择监听单一接口发起的委托方法。如果你想添加自定义开发或长按手势集合视图,配置你的手势识别器的值集合视图已经使用不同的值。例如,您可以配置一个点击手势识别器进行回应。

清单4 - 2显示了如何使集合视图响应你的手势而不是倾听细胞选择/高亮显示。因为集合视图不使用手势识别器来启动其委托方法,您的自定义手势识别器被推迟优先于默认选择监听器注册其他的触摸事件通过设置delaysTouchesBegan财产的手势识别器是或取消触摸事件的手势识别器的cancelsTouchesInView属性设置为YES。只要点击注册,先看看你的手势识别器应该优先。如果输入手势识别器是无效的,那么委托方法将称为正常。

`UITapGestureRecognizer* tapGesture = [[UITapGestureRecognizer alloc] initWithTarget:self action:@selector(handleTapGesture:)];
tapGesture.delaysTouchesBegan = YES;
tapGesture.numberOfTapsRequired = 2;
[self.collectionView addGestureRecognizer:tapGesture];
`

###操纵单元和视图 
你如何使用手势识别器来操纵单元和视图依赖于类型的操作计划。可以在执行简单的插入和删除操作方法的标准手势识别器。但是如果你计划更复杂的操作,您可能需要定义一个自定义手势识别器自己来跟踪触摸事件。

一种类型的操作,需要自定义手势识别器细胞集合视图中从一个位置移到另一个地方。将单元最直接的方法是从集合视图(暂时)删除它,使用手势识别器拖在一个可视化表示的单元,然后在其新位置插入单元时触摸事件结束。所有这一切需要自己管理触摸事件,与布局密切合作对象来确定新插入的位置,操纵数据源发生变化,然后插入项目在新位置。　　　　

关于创建自定义手势识别器的更多信息,请参见[事件处理指南iOS](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40009541)。
