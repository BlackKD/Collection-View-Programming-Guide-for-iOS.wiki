# Introduction
## 关于ios集合视图
集合视图是一种通过使用灵活多变的布局展现一组命令的数据项。集合视图的最常见的用途是展示一个网状的安排的项目,但在iOS集合视图不仅仅能够展示是行和列。通过集合视图,通过子类化的布局可定义精确的视觉元素,可以动态地改变,所以你可以实现网格,堆栈,循环布局,动态改变布局,或任何你可以想象类型的安排。
集合视图在展示时保持严格分离的数据和数据的视觉元素。在大多数情况下,您的应用程序只负责管理数据。应用程序还提供了用于呈现的视图对象,数据。之后,集合视图需要你的视图,并且将所有的工作定位在屏幕上。它通过结合一个布局对象来实现工作,它指定位置和视觉属性视图,可以派生子类去适合您的应用程序的具体需求。因此,您提供的数据,布局对象所提供的位置信息,集合视图合并两部分,以实现最终的外观。
### 纵观
标准的iOS集合视图类提供的所有你需要的函数去实现简单的网格。还可以扩展标准的类去支持自定义布局和特定的交互与布局。
### 集合视图管理数据驱动视图的可视化展示
集合视图促进了演示应用程序提供的数据驱动视图。集合视图的唯一关心的是把你的视图和给他们设定一个特定的方式。集合视图的内容是表示和安排你的视图,而不是他们的内容。理解集合视图之间的相互作用,其数据来源,布局对象,和您的自定义对象在应用程序中使用集合视图来说是至关重要的,特别是在需要智能和高效的方法的时候。
相关章节：
[集合视图基础](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CollectionViewBasics/CollectionViewBasics.html#//apple_ref/doc/uid/TP40012334-CH2-SW1)
[设计你的数据和授权](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CreatingCellsandViews/CreatingCellsandViews.html#//apple_ref/doc/uid/TP40012334-CH7-SW1)
### 流布局支持网格和其他面向行的展示
流布局对象是一个具体的布局对象由UIKit提供。您通常使用流布局对象来实现网格,它包括,行和列的要素,但流布局支持任何类型的线性流。因为这不仅仅是网格,您可以使用流布局创建有趣的内容和灵活的安排都无论有或没有子类化。流布局支持项目的大小不同,可变间距的对象,自定义页眉和页脚,和定制边界而没有子类化。并且子类化允许您调整进流布局类的行为或更多。
相关章节：
[使用流布局](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/UsingtheFlowLayout/UsingtheFlowLayout.html#//apple_ref/doc/uid/TP40012334-CH3-SW1)
### 手势识别器可用于单元格和布局操作