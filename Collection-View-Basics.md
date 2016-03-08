# 集合视图基础
屏幕上显示其内容,集合视图与许多不同的对象合作。一些对象是定制的,必须由应用程序提供的。例如,您的应用程序必须提供一个数据源对象,描述集合视图显示有多少物品。其他对象由UIKit提供为基本的集合视图设计的一部分。　　　　
如表,视图是面向数据对象集合的实现涉及应用程序的对象的协作。了解在您的代码中你要做的需要一点背景信息关于集合视图实现方式。
### 类和协议实现集合视图
>顶层控制和管理
`UICollectionView
UICollectionViewController`

UICollectionView对象定义的可见区域集合视图的内容。这个类从UIScrollView可以包含一个大的可滚动区域。这个类还促进了表示你的数据基于布局对象的布局信息。　　
UICollectionViewController对象提供视图控制器级管理支持集合视图。它的使用是可选的。

> 内容管理
`UICollectionViewDataSource
UICollectionViewDelegate`协议

数据源对象是集合视图最重要的对象,您必须提供。数据源管理的内容集合视图并创建所需的视图呈现内容。实现一个数据源对象,你必须创建一个对象符合UICollectionViewDataSource协议。　　
集合视图的委托对象允许您拦截有意的消息集合视图和自定义视图的行为。例如,您使用一个委托对象跟踪的选择和凸显集合中的项目视图。与数据源对象不同,委托对象是可选的。　　
关于如何实现数据源的信息和委托对象,参考[设计你的数据源和委托](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CreatingCellsandViews/CreatingCellsandViews.html#//apple_ref/doc/uid/TP40012334-CH7-SW1)。

> 展示
`UICollectionReusableView
UICollectionViewCell`

所有视图显示在一个集合视图必须是UICollectionReusableView类的实例。这类支持一个在使用集合视图中的回收机制。回收的观点(而不是创建新的)提高了性能,特别是提高了它在滚动时的效率。　　
UICollectionViewCell对象是一种您使用的主要数据项时特定类型的可重用的视图。

> 布局
`UICollectionViewLayout
UICollectionViewLayoutAttributes
UICollectionViewUpdateItem`

UICollectionViewLayout布局对象的子类负责定义的位置,大小,和视图单元，以及可重用的属性视图的集合视图。　　
在布局过程中,布局对象创建布局属性对象(UICollectionViewLayoutAttributes类的实例),告诉集合视图,以及如何显示单元和可重用的视图。　　布局对象接收UICollectionViewUpdateItem类的实例时在集合视图总对数据项插入、删除或移动。你永远不需要自己创建这个类的实例。　　
关于布局对象的更多信息,请参阅[布局对象控制可视化表示](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CollectionViewBasics/CollectionViewBasics.html#//apple_ref/doc/uid/TP40012334-CH2-SW14)。

> 流布局
`UICollectionViewFlowLayout
UICollectionViewDelegateFlowLayout protocol`

UICollectionViewFlowLayout类是一个具体的布局对象用来实现网格或其他基于行的布局。您可以按原样使用类或与委托基于流的对象,它允许您自定义动态布局信息。

图1 - 1显示集合视图与相关联的核心对象之间的关系。集合视图得到单元显示信息的数据源。数据源和委托对象定制对象所提供的应用程序,用于管理内容,包括单元的选择和凸显。布局对象负责决定在这些单元归属并发送信息给集合视图通过一个或多个布局属性对象的形式。然后集合视图合并布局信息与实际单元(和其他视图)来创建最终的视图呈现。

![图1-1合并内容和布局来创建最终的展示](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/cv_objects_2x.png)