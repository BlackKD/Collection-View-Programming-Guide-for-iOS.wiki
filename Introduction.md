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
像所有的视图,您可以将手势识别器来完成对视图的内容的操作。因为一个集合视图包含多个视图的合作,它有助于理解一些基本的技术将手势识别器纳入集合视图。您可以使用手势识别器来调整布局属性或操作集合视图中的条目。
相关章节：
[合并的手势支持](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/IncorporatingGestureSupport/IncorporatingGestureSupport.html#//apple_ref/doc/uid/TP40012334-CH4-SW1)
### 自定义布局让你超越网格
子类为您的应用程序实现自定义布局的基本布局对象。尽管设计一个自定义布局通常并不需要大量的代码,你越了解布局工作,就可以更好的有效设计你的布局对象。指南的最后一章主要讨论一个项目与一个完整的示例实现一个自定义的布局。
相关章节：
[创建自定义布局](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CreatingCustomLayouts/CreatingCustomLayouts.html#//apple_ref/doc/uid/TP40012334-CH5-SW1)
[自定义布局：一个有效的例子](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/AWorkedExample/AWorkedExample.html#//apple_ref/doc/uid/TP40012334-CH8-SW6)
## 预备知识
在阅读本文之前,您应该有一个坚实的理解关于视图在iOS应用程序中扮演的角色。如果你是新的iOS编程者和不熟悉iOS视图体系结构,读阅读这本书之前查看iOS编程指南。
## 参见
集合视图在这两个给用户命令数据中有点相关的表视图,。表视图的实现类似于标准的集合视图(它使用所提供的流布局)在其使用的例如索引路径,单元,视图回收。然而,表视图的可视化表示是单列布局,而集合视图可以支持许多不同的布局。关于表视图的更多信息,请参见表格视图为iOS编程指南。[ios视图指南](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/TableView_iPhone/AboutTableViewsiPhone/AboutTableViewsiPhone.html#//apple_ref/doc/uid/TP40007451)