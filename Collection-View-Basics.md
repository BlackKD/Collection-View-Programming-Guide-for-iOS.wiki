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

当创建一个集合视图界面,首先UICollectionView对象添加到你的故事板或nib文件。作为集合视图的中央枢纽,控制的所有其他对象。添加该对象之后,就可以开始配置任何相关对象,如数据源或委托。所有的配置都是围绕集合视图本身。例如,你永远不会创建一个布局对象却还没有创建一个集合视图对象。

### 可重用视图提高性能
集合视图使用视图回收程序来提高效率。视图错开了,他们从视图中移走并放在一个重用队列,而不是删除。新内容在屏幕上滚动,视图从队列中删除和改转化为新内容。为了方便回收和重用,所有视图显示的集合视图必须来自UICollectionReusableView类。

集合视图支持三种不同的类型的可重用视图,每个都有一个特定预期用途:
* 单元展示时集合视图的主要内容。单元是目前的工作内容为单个从您的数据源对象产生的项目。每个单元都必须是UICollectionViewCell类的一个实例,你可以根据需要通过子类来展示你的内容。单元对象提供内在的支持管理他们自己的选择和突出的状态。强调实际应用到单元,必须编写自定义代码。实现单元突出显示/选择的更多信息,请参阅[管理负责选择和视觉亮点](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CreatingCellsandViews/CreatingCellsandViews.html#//apple_ref/doc/uid/TP40012334-CH7-SW8)。

* 补充视图显示信息部分。像单元,补充视图是数据驱动的。不同的单元,补充视图不是强制性的,和他们的用法和位置控制通过布局对象使用。例如,流动布局支持页眉和页脚为可选补充视图。

* 装饰的视图是全局拥有的视觉装饰布局对象并不是绑定到任何数据源中的数据对象。例如,一个布局对象可以使用装饰视图来实现一个自定义背景显示。

不同于表视图,集合视图对单元没有特定的风格和数据源提供的补充视图。相反,基本可重用视图类为你修改空白画布。例如,您可以使用它们来构建小视图层次结构,显示图像,甚至画动态内容。　　
　　
您的数据源对象负责提供使用的细胞和补充的观点相关的集合视图。然而,从来不直接创建视图的数据源。当你要求一个视图,数据源出列的视图所需的类型使用集合视图的方法。出列过程总是返回一个有效的视图,通过从重用检索一个队列或使用一个类,nib文件或故事板提供了创建一个新视图。　　　　

如何创建和配置视图信息从你的数据源,看到[单元配置和实现视图](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CreatingCellsandViews/CreatingCellsandViews.html#//apple_ref/doc/uid/TP40012334-CH7-SW6)


###布局对象控制可视化表示
布局对象单独负责确定位置和视觉样式集合视图内的控件。尽管你的数据源对象提供了视图和实际内容,布局对象决定了大小、位置和其他属性的视图。这种分离的责任可以由应用程序管理动态改变布局而不改变任何数据对象。

集合视图使用的布局过程有关,但不同于其他应用程序使用的布局过程的观点。换句话说,不要混淆什么布局对象与layoutSubviews方法重新定位子视图在父视图中。布局对象从来不直接接触它管理的视图,因为它实际上不拥有任何这些视图。相反,它生成的属性描述的位置,大小,和视觉外观的单元,补充视图,和装饰视图都是集合视图。然后的工作集合视图将这些属性应用到实际的视图对象。

是没有限制的布局对象如何影响视图集合视图。一个布局对象可以移动一些不是其他人的视图。它可以移动很少的视图,也可以移动它们随机在屏幕上。它甚至可以重新定位的视图没有任何顾及周围的观点。例如,布局对象可以相互拥挤的视图如果它想要的。唯一的限制是你想让你的应用程序布局对象如何影响视觉风格。

图1 - 2显示垂直滚动流布局安排其单元和补充视图。在垂直滚动流布局,内容区域的宽度是固定的,高度成长,以适应内容。计算面积、布局对象视图和单元一次的地方,选择最合适的位置。在流布局的情况下,单元的大小和补充的单元被指定为属性,布局对象或通过使用一个委托。计算布局只是使用这些属性将每个视图放置在合适的位置。

![图1-2布局对象提供布局指标](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/cv_layout_basics_2x.png)

布局对象控制的不仅仅是他们的视图的大小和位置。布局对象可以指定其他与视图相关的属性,比如它的透明度,其在三维空间变换,它的可见性(如果有的话)高于或低于其他视图。这些属性让你创造更多有趣的布局。例如,您可以通过将视图创建堆栈的单元,改变他们的z值,或者你可以使用在任何轴旋转的变换。　　　　
详细信息如何布局集合视图对象履行其职责,看到[创建自定义布局](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CreatingCustomLayouts/CreatingCustomLayouts.html#//apple_ref/doc/uid/TP40012334-CH5-SW1)。

### 集合视图自动启动移动
集合视图构建在基本层面上支持移动。当你插入(或删除)项目或部分,集合视图自动受变更影响的任何视图。例如,当你插入一个项目,项目在插入点之后通常转移到新项目腾出空间。集合视图可以创建这些移动,因为它检测到当前位置的物品,可以计算出最终的位置插入后发生。因此,它可以激活每一项从初始位置到最终位置。

除了自动插入、删除和移动操作,你可以在任何时间和无效布局强迫它重新计算布局属性。无效的布局并不直接操控自动移动项目;无效布局时,集合视图显示项目在他们的新职位没有自动移动计算他们。相反,在一个自定义的布局,您可以使用这种行为定期为单元并创建一个自动移动。