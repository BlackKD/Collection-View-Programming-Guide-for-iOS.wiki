# 使用流布局
你可以安排项目视图使用一个具体的布局对象集合,UICollectionViewFlowLayout类。流布局实现了一个基于行的打破布局,这意味着布局对象沿着这条线的地方单元一个线性路径和适合许多单元。布局对象运行时当前行上的房间,它会创建一个新行给布局过程。图3 - 1显示了这个看起来像一个卷轴垂直流布局。在这种情况下,线路布局水平与每个新行定位低于前一行。单元在一个部分可以可选地包围部分页眉和页脚部分的视图。

![ Laying out sections and cells using the flow layout](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/flow_horiz_headers_2x.png)

您可以使用流布局来实现网格,但你也可以用它来更多。线性布局的概念可以应用到许多不同的设计。例如,你可以调整间距沿着滚动创建一行项维度，而不是一个网格的物品。项目也可以大小不同,收益更不对称比传统的网格,但仍有一个线性流。有很多可能性。　　　　

您可以配置流动布局以编程方式或在Xcode中使用界面构建器。配置流布局的步骤如下: 　
　　　
* 创建一个流布局对象,并将其分配给你的集合视图。　　
* 配置单元的宽度和高度。　　
* 设置间距选项(根据需要)线路和项目。　　
* 如果你想要一节页眉或页脚部分,指定它们的大小。　　
* 设置滚动的方向

> 重要:至少,您必须指定单元的宽度和高度。如果你不,你的项目默认的宽度和高度为0,永远不会是可见的。

### 自定义流布局属性

流布局对象公开几个属性配置你的内容的外观。设置时,这些属性应用于所有项目同样的布局。例如,设置单元格大小使用itemSize流布局对象的属性使所有的单元有相同的大小。　　　　

如果你想要不同的间距或大小项目动态,可以使用的方法UICollectionViewDelegateFlowLayout协议。你实现这些方法在同一委托对象分配给集合视图本身。如果一个给定的方法存在,流动布局对象调用方法,而不是使用固定值。您的实现必须返回相应的值的集合中的项目视图。

### 指定项目大小的流动布局
如果所有的项目集合视图是相同的大小,分配适当的宽度和高度值itemSize流布局对象的属性。(总是指定物品的大小分。)这是最快的方式来配置布局对象内容的大小不会变化。　　　　

如果你想为你的单元指定不同的大小,你必须实现collectionView:布局:sizeForItemAtIndexPath:方法集合视图委托。您可以使用所提供的索引路径信息返回相应项的大小。在布局、布局对象流中心项目垂直于同一条直线,如图3 - 2所示。项目的整体高度或宽度线由最大的项维度决定。

![ Items of different sizes in the flow layout](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/flow_horiz_layout_uneven_2x.png)

> 当你为单元指定不同大小,一行物品的数量可以从线间各不相同。

### 指定项目和流之间的空间

使用流布局,您可以指定项目之间的最小间距相同的流和连续的流之间的最小间距。请记住,您提供的间距只有最小间距。因为它列出了内容,布局对象可能会增加物品之间的间距大于一个指定的值。当项目被提出是不同的大小布局对象可能同样增加实际的行间距。

在布局中,流动布局对象将条目添加到当前行,直到没有足够的空间来适应整个项目。如果行就足以适合不可或缺的条目的数量没有多余的空间,然后项目之间的空间就等于最小间距。结束时如果有多余的空间,布局对象增加了interitem间距直到线边界内的物品适合均匀,如图3 - 3所示。增加间距提高项目的整体外观,防止大的差距在每一行的结束。

![Actual spacing between items may be greater than the minimum](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/flow_item_spacing_2x.png)

对于内部流间距,流动布局对象使用相同的技术,它为项目间距服务。如果所有的项目都是一样的大小,布局能够尊重绝对最小线间距值,所有项目在一行似乎间隔从下一行的项目。如果项目是不同的尺寸,实际的个别项目之间的间距可以有所不同。　　　　

图3 - 4说明发生了什么使得项目时最小线间距的大小不同。用不同大小的物品,流动布局对象选择的项目每一行的维度在滚动方向上是最大的。例如,在一个垂直滚动的布局中,它看起来在每一行项目的最大高度。然后将这些物品之间的间距设置为最小值。如果物品在不同的部分,如图,实际的流之间的间距远大于最小值。

![Line spacing varies if items are of different sizes](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/flow_line_spacing_2x.png)

与其他流布局属性,您可以使用固定间距值或动态变化的值。行间距为一节节的基础上处理项目。因此,线和内部项目间距是相同的所有的物品在一个给定的部分但部分之间可能会有所不同。设置静态间距的使用minimumLineSpacing和minimumInteritemSpacing属性流布局对象或使用collectionView:布局:minimumLineSpacingForSectionAtIndex:collectionView:布局:minimumInteritemSpacingForSectionAtIndex:集合视图委托的方法。

### 使用部分插入调整内容的边缘
插入部分的可用空间是一种调整布局单元的方式。您可以使用插页插入空间后一节的页眉前视图和页脚视图。您还可以使用插入周围空间的内容。图3 - 5演示了插入如何影响垂直滚动流中的一些内容布局。

![ Section insets change the available space for laying out cells](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/flow_section_insets_2x.png)

因为插入减少可用的空间布局单元,您可以使用它们来限制单元的数量在一个给定的流中。指定的插入的滚动方向收缩每一行空间的一种方式。如果你把这些信息与一个合适的单元尺寸进行控制,你可以控制每一行单元的数量在。

### 知道什么时候划分流布局

虽然您可以非常有效地使用没有子类化的流布局,还有的时候你可能需要子类所需要的行为。表3 - 1列出了一些场景的子类化UICollectionViewFlowLayout必须达到期望的效果。

* 你想要为你的布局添加新的补充视图
> 标准流程布局类只支持部分页眉和页脚部分的观点,也没有展示的视图。
以支持额外的补充和展示的视图,你至少需要覆盖以下方法: 　　
1. layoutAttributesForElementsInRect(必需): 　　
1. layoutAttributesForItemAtIndexPath(必需): 　　
1. layoutAttributesForSupplementaryViewOfKind:didselectrowatindexpath:(支持新补充的观点) 　　
1. layoutAttributesForDecorationViewOfKind:didselectrowatindexpath:(支持新的装饰视图) 　　

在你的layoutAttributesForElementsInRect:方法中,您可以调用super布局属性的单元,然后添加任何新的补充或展示的属性视图中指定的矩形。使用其他方法来提供属性需求。　　
信息提供属性视图布局时,看到创建布局属性和提供服务于已给矩形项目的布局。

* 你想调整被返回的流布局的布局属性
> 覆盖layoutAttributesForElementsInRect:方法和任何方法返回布局属性。你的方法的实现应该叫super,修改父类所提供的属性,然后返回。　　本系列深入这些方法需要什么,看到创建布局属性和提供在一个给定的矩形布局属性项。

* 您想要添加新的单元和视图布局属性
> 创建一个自定义子类UICollectionViewLayoutAttributes和添加任何您需要的属性来表示您的自定义布局信息。　　
子类UICollectionViewFlowLayout和覆盖layoutAttributesClass方法。在你实现的方法,返回您的自定义子类。　　
你也应该覆盖layoutAttributesForElementsInRect:方法,layoutAttributesForItemAtIndexPath:方法,和任何其他方法返回布局属性。在定制实现中,你应该设定的值定义任何自定义属性。

* 你想为被插入或删除项目指定初始或最后的位置
* 默认情况下,一个简单的为消失的项目创建动画被插入或删除。要创建自定义动画,必须覆盖的部分或全部以下方法: 　　1. initialLayoutAttributesForAppearingItemAtIndexPath: 　　1. initialLayoutAttributesForAppearingSupplementaryElementOfKind:didselectrowatindexpath: 　　1. initialLayoutAttributesForAppearingDecorationElementOfKind:didselectrowatindexpath: 　　1. finalLayoutAttributesForDisappearingItemAtIndexPath: 　　1. finalLayoutAttributesForDisappearingSupplementaryElementOfKind:didselectrowatindexpath: 　　1. finalLayoutAttributesForDisappearingDecorationElementOfKind:didselectrowatindexpath: 　　
在你实现这些方法,指定属性之前你希望每个视图后被插入或删除。流布局对象使用您提供的属性动画插入和删除。
如果你重写这些方法,还建议您覆盖prepareForCollectionViewUpdates:和finalizeCollectionViewUpdates方法。您可以在当前周期使用这些方法来跟踪哪些项目被插入或删除。　　
如何插入和删除工作的更多信息,参见[Making Insertion and Deletion Animations More Interesting.](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CreatingCustomLayouts/CreatingCustomLayouts.html#//apple_ref/doc/uid/TP40012334-CH5-SW13)。

实例中,正确的做法是从头开始创建一个自定义布局。在你决定这样做,之前花时间去考虑是否真的是必要的。流布局提供了大量的可定制的行为,适合许多不同种类的布局,因为它提供给你,它是易于使用和包含大量的优化效率。然而,这一切并不是说你不应该创建一个自定义布局,因为在某些情况下,这样做绝对有意义。流布局限制滚动方向一个方向,所以,如果你的布局包含的内容比屏幕的范围延伸的更远,两个方向,一个自定义布局实现更有意义。创建一个自定义布局和布局是正确的决定,如果你不是一个网格或涂布生产线布局,正如上述所描述，或者如果你得布局中的项目移动的很频繁使得划分这个流布局是比创建你自己的更加复杂。

更多信息关于原始的布局，请看[Creating Custom Layouts](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CreatingCustomLayouts/CreatingCustomLayouts.html#//apple_ref/doc/uid/TP40012334-CH5-SW1)