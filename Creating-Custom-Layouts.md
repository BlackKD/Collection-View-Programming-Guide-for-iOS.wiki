# 创建自定义布局
在你开始构建定制的布局,考虑是否真的有必要这样做。UICollectionViewFlowLayout类提供了大量的行为已经被优化的效率,可以适应在几个方面来实现许多不同类型的标准布局。唯一一次考虑实现一个自定义的布局在下列情形: 　　　　

* 你想要的布局看起来一点也不像网格或基于行的打破布局(布局的物品放入一行直到满了,然后继续到下一行,直到所有物品放置)或需要不止一个方向滚动。　　
* 你想改变所有细胞的位置足够频繁,更多的工作要修改现有的流动布局比创建一个自定义布局。

好消息是,从一个API的角度来看,实现一个自定义的布局并不困难。最难的部分是执行所需的计算来确定项目布局的位置。当你知道这些物品的位置,提供这些信息集合视图是非常简单的。

### 子类化UICollectionViewLayout
对于自定义布局,你想UICollectionViewLayout子类,这为您提供了一个新的起点为您设计。只有少数的方法为您的布局提供核心行为对象,并需要您的实现。其余的方法是在你的覆盖需要调整布局的行为。核心方法处理以下关键任务: 　　　　

* 指定滚动的内容区域的大小。　　
* 为单元提供属性对象构成你的布局和视图,以便集合视图可以获得每个单元和视图位置。

虽然您可以创建一个功能布局对象实现的核心方法,你的布局可能会更吸引人,如果你实现的几个可选的方法。　　　　

布局对象使用的数据源提供的信息创建集合视图的布局。你的布局与数据源通信通过调用方法collectionView属性,可以在所有的布局方法。记住你的集合视图布局过程中知道或不知道。由于布局过程正在进行中,集合视图不能追踪视图的布局或定位。所以即使布局对象不会限制你调用任何集合视图的方法,除了必要的数据避免依靠集合视图来计算你的布局。

### 理解核心布局过程
集合视图的工作直接与您的自定义布局对象来管理整个布局的过程。集合视图时确定需要布局信息,它要求您的布局对象提供。例如,集合视图要求布局信息时首先显示或大小。你也可以告诉集合视图更新其布局明确通过调用invalidateLayout布局对象的方法。该方法扔掉现有的布局信息和强力布局对象生成新的布局信息。

> 小心不要混淆布局对象的invalidateLayout方法集合视图的reloadData方法。调用invalidateLayout方法并不一定导致集合视图扔掉现有细胞和子视图。相反,它力量布局的布局对象重新计算所有属性移动和添加或删除项目时是必要的。如果数据源中的数据发生了变化,reloadData方法是合适的。不管你如何发起一个布局更新,实际的布局过程是相同的。

在布局过程中,你的布局对象的集合视图调用特定方法。这些方法你的机会来计算项目的位置,并提供所需要的主要信息的集合视图。其他方法可能是,但这些方法总是在布局过程中按照以下顺序: 　　　　

1. 使用prepareLayout方法执行预先计算需要提供布局信息。　　
1. 使用collectionViewContentSize方法返回整个内容区域的总体规模基于初始计算。　　
1. 使用layoutAttributesForElementsInRect:方法返回单元和视图的属性指定的矩形。

![Laying out your custom content](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/cv_layout_process_2x.png)

prepareLayout方法是你的机会,需要执行任何计算来确定细胞的位置和视图的布局。至少,你应该计算足够的信息在这个方法能够返回整个内容区域的大小,你返回到步骤2中集合视图。　　　　

集合视图使用适当大小来配置其滚动视图的内容。例如,如果你的计算内容大小的范围扩大过去当前设备的垂直和水平地屏幕,滚动视图调整允许滚动同时在两个方向上。与UICollectionViewFlowLayout不同,它不默认情况下调整布局的内容只有一个方向滚动。

基于当前滚动位置,然后集合视图调用你的layoutAttributesForElementsInRect:方法要求细胞和视图的属性在一个特定的矩形,这可能是也可能不是一样的可见的矩形。后返回信息,核心布局过程有效地完成。
　　　　
布局完成之后,你的单元和视图的属性保持不变,直到你或集合视图的布局将会失效。布局对象的调用invalidateLayout方法导致布局过程重新开始,开始一个新的调用prepareLayout方法。集合视图还可以在滚动你的布局自动失效。如果用户滚动内容,集合视图调用布局对象的shouldInvalidateLayoutForBoundsChange:如果是的方法和无效方法返回的布局。

> 记住调用invalidateLayout方法不立即开始布局更新过程很有用。仅仅标志着布局方法和数据是不一致的,需要被更新。下一个视图更新周期期间,集合视图查看其布局是否已经用过了,如果是更新它。事实上,你可以多次调用invalidateLayout方法在不触发立即接二连三的布局更新每一次。

### 创建布局属性

你的布局属性对象负责UICollectionViewLayoutAttributes类的实例。这些实例可以在各种不同的方法创建在您的应用程序。当你的应用程序不处理成千上万的项目,创建这些实例是有意义的而准备的布局,因为布局信息可以缓存和引用,而不是计算。如果预先计算的所有属性的成本超过缓存的应用程序的好处,同样容易创建当他们请求中的属性。　　　　

无论如何,在创建UICollectionViewLayoutAttributes类的新实例时,使用下面的类方法之一: 　
　　　
1. layoutAttributesForCellWithIndexPath: 　　
1. layoutAttributesForSupplementaryViewOfKind:withIndexPath: 　　
1. layoutAttributesForDecorationViewOfKind:withIndexPath:

你必须使用正确的类方法基于视图显示的类型,因为信息请求的集合视图使用适当的类型的视图从数据源对象。使用不正确的方法在错误的地方和你的布局没有出现的地方使集合视图创建错误的视图。

创建每个属性对象后,相应的视图设置相关的属性。至少,设置视图的大小和位置的布局。在布局的视图重叠的情况下,分配一个值zIndex属性,以确保一致的顺序重叠的观点。其他属性允许你控制细胞的可见性或外观或视图,可以根据需要改变。如果标准属性类不适合应用程序的需要,你可以存储其他子类和扩大每个视图的信息。当子类化布局属性,它要求你实现isEqual:方法比较您的自定义属性,因为集合视图使用这种方法对它的一些操作。　　　　

关于布局属性的更多信息,请参见[UICollectionViewLayoutAttributes类参考](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewLayoutAttributes_class/index.html#//apple_ref/doc/uid/TP40012183)。

### 在一个给定的矩形为项目提供布局属性

在最后一步的布局过程中,集合视图调用你的布局对象的layoutAttributesForElementsInRect:方法。这种方法的目的是为每一个单元,补充提供布局属性和展示认为相交指定的矩形。大可滚动的内容区域,集合视图可能只要求目前可见的物品的属性部分的内容区域。在图5 - 2中,当前可见的内容,你的布局对象需要创建属性对象是单元6到20连同第二头视图。你必须准备提供布局属性集合视图的任何部分内容区。这些属性可以用来促进动画插入或删除项目。

![Laying out only the visible views](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/cv_visible_elements_2x.png)

因为layoutAttributesForElementsInRect:方法叫做布局对象的prepareLayout方法后,你应该已经有你需要的大部分信息为了返回或创建所需的属性。实现你的layoutAttributesForElementsInRect:方法遵循这些步骤: 　　　　

1. 遍历数据生成的prepareLayout方法访问缓存属性或创建新的。　　
1. 检查每个项目的框架是否相交的矩形传递到layoutAttributesForElementsInRect:方法。　　
1. 对于每个交叉项,添加对应的UICollectionViewLayoutAttributes对象数组。　　
1. 返回集合视图布局属性的数组。

这取决于你如何管理你的布局信息,您可能创建UICollectionViewLayoutAttributes对象prepareLayout方法或等待,用你的layoutAttributesForElementsInRect:方法。而形成一个实现匹配您的应用程序的需要,记住缓存布局信息的好处。计算新的布局属性反复单元是一项昂贵的操作,可以产生明显的负面影响在你的应用程序的性能。当你的项目集合视图管理很大,也许更有意义(性能)请求时创建布局属性。这仅仅是一种最有意义的找出这对你的应用策略。

> 布局对象还需要能够提供布局属性对个别项目的需求。集合视图可能要求信息以外的正常布局过程有几个原因,包括创建适当的动画。关于提供布局属性需求的更多信息,参见提供布局属性需求。

一个特定的例子,一个如何实现layoutAttributesForElementsInRect:看[Providing Layout Attributes](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/AWorkedExample/AWorkedExample.html#//apple_ref/doc/uid/TP40012334-CH8-SW9)。

### 提供布局属性需求
集合视图定期询问你的布局对象提供属性以外的个别项目正式布局过程。例如,集合视图要求这些信息为一个项目配置插入和删除时的动画效果。布局对象必须准备为每个单元提供布局属性,辅助视图和展示它支持的视图。这可以通过重写下列方法: 　　　　

1. layoutAttributesForItemAtIndexPath: 　　
1. layoutAttributesForSupplementaryViewOfKind:didselectrowatindexpath: 　　
1. layoutAttributesForDecorationViewOfKind:didselectrowatindexpath:

实现这些方法的检索当前布局给定单元或视图的属性。每一个自定义布局对象预计实现layoutAttributesForItemAtIndexPath:方法。如果你的布局不包含任何补充观点,您不需要覆盖layoutAttributesForSupplementaryViewOfKind:didselectrowatindexpath:方法。同样的,如果它不包含装饰视图,您不需要覆盖layoutAttributesForDecorationViewOfKind:didselectrowatindexpath:方法。返回属性时,你不应该更新布局属性。如果你需要改变布局信息,布局对象失效,让它在随后的布局周期更新数据。

### 使用连接您的自定义布局
有两种方法可以联系您的自定义集合视图布局:以编程方式或通过故事板。集合视图链接通过一个可写属性,其布局collectionViewLayout。设置布局定制实现,设置你的集合视图的布局属性定制布局对象的一个实例。清单5 - 1显示了所需的代码。

`self.collectionView.collectionViewLayout = [[MyCustomLayout alloc] init];`

否则,从你的故事板,打开文档大纲面板,并选择您的集合视图(控制器)的下拉菜单中列出。与选择的集合视图,打开属性检查器工具面板,和下面部分标记集合视图改变布局选项从流到自定义。下面的选项类从滚动方向的变化,现在,你可以选择定制布局类。

## 使您的自定义布局更迷人
为每个单元提供布局属性和视图布局过程中是必需的,但也有其他的行为可以用您的自定义布局改善用户体验。实施这些行为是可选的,但是建议您这样做。

### 通过补充提升内容的观点
补充观点分开集合视图的细胞,有其自己的一套布局属性。像单元一样,这些视图提供的数据源对象,但是他们的目的是提高你的应用的主要内容。例如,UICollectionViewFlowLayout使用补充页眉和页脚视图部分。另一个应用程序可以使用补充的观点给每个单元 自己的文本标签来显示该细胞的信息。像集合视图细胞,补充视图进行回收过程优化的资源使用的集合视图。因此,你的应用程序中使用的所有补充视图应该从UICollectionReusableView类再细分。

辅助视图添加到布局的步骤如下: 　　　　

1. 注册你的辅助视图集合视图的布局对象使用registerClass:forSupplementaryViewOfKind:withReuseIdentifier:或registerNib:forSupplementaryViewOfKind:withReuseIdentifier:方法。　　
1. 在您的数据源,实现collectionView:viewForSupplementaryElementOfKind:didselectrowatindexpath:。因为这些观点是可重用的,叫dequeueReusableSupplementaryViewOfKind:withReuseIdentifier:forIndexPath:出列,或创建新的可重用视图和任何必要的数据集返回之前。　　
1. 创建布局属性对象为你补充的观点就像你做的细胞。　　
1. 包括这些布局属性返回的数组中的对象属性layoutAttributesForElementsInRect:方法。　　
1. 实现layoutAttributesForSupplementaryViewOfKind:didselectrowatindexpath:retu方法

创建对象的属性补充视图的过程在您的自定义布局几乎相同的细胞的过程,但不同一个自定义布局可以有多个类型的补充意见,但仅限于一种类型的细胞。这是因为补充的观点是为了提高主要内容,因此分开。有很多方法应用的内容可以补充,所以每个辅助视图的方法指定哪一种观点是写给区别于他人,让你的布局基于其类型正确地计算它的属性。注册时使用的辅助视图,您提供的字符串使用布局对象区分别人的视图。一个例子，将补充的视图纳入您的自定义布局,在你的默认布局结合辅助视图，参考[Incorporating Supplementary Views](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/AWorkedExample/AWorkedExample.html#//apple_ref/doc/uid/TP40012334-CH8-SW2)

### 包括在您的自定义布局装饰的布局
装饰的视图是视觉展示增强集合视图的外观布局。与单元和补充意见,装饰的视图仅提供视觉内容,因此独立于数据源。您可以使用它们来提供自定义背景,填写单元周围的空间,甚至如果你想模糊的细胞。装饰视图定义和管理完全由布局对象,不与集合视图的数据源对象交互。

添加装饰视图布局,做到以下几点:

1. 注册您的装饰与布局对象视图使用registerClass:forDecorationViewOfKind:或registerNib:forDecorationViewOfKind:方法。尽管这种方法类似于注册单元和补充视图,记住注册装饰的观点发生在布局对象,不是在数据源。　　
1. 在你的布局对象的layoutAttributesForElementsInRect:方法,为您的装饰创建属性视图同样为你的单元和补充视图。　　
1. 实现layoutAttributesForDecorationViewOfKind:didselectrowatindexpath:方法在你的布局对象并返回当被问及装饰的属性视图。　　
1. 可选地,实现initialLayoutAttributesForAppearingDecorationElementOfKind:didselectrowatindexpath:finalLayoutAttributesForDisappearingDecorationElementOfKind:didselectrowatindexpath:外观和消失方法来处理动画。
更多的资料请查看[Making Insertion and Deletion Animations More Interesting](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CreatingCustomLayouts/CreatingCustomLayouts.html#//apple_ref/doc/uid/TP40012334-CH5-SW13)

装饰视图的创建过程是不同于单元和补充视图的过程。注册一个类或nib文件是你所需要做的,以确保装饰创建视图时是必要的。因为他们是纯粹的视觉,装饰的视图是不需要任何配置超出已经做的nib文件或对象的initWithFrame:提供方法。由于这个原因,当需要装饰的视图是,集合视图为您创建和应用属性提供的布局对象。任何装饰的视图仍然应该UICollectionReusableView因为布局的一个子类对象使用的回收机制为其装饰的视图。

> 在创建装饰的属性视图时,不要忘记考虑zIndex属性。你可以使用zIndex属性层装饰背后的视图(或者,如果你喜欢,前面的)显示单元和补充视图。

### 进行插入和删除动画更有趣
插入和删除单元和视图布局提出了一个有趣的挑战。插入一个单元可能导致其他单元和视图的布局变化。尽管布局对象知道如何变换现有单元和视图从当前位置到新地点,但是是它没有当前位置的单元被插入前。而不是插入新的没有动画的单元,集合视图要求布局对象提供一组初始属性使用动画。同样的,当一个单元被删除,集合视图要求最终属性的布局对象提供一组用于端点的动画。

为了了解初始属性的工作,它有助于从一个例子中分析。开始布局(图5 - 3)显示一个最初的集合视图仅包含三个单元。当插入一个新单元,集合视图布局对象提供初始属性要求单元被插入。在这种情况下,布局对象集的初始位置单元集合视图的中间和其α值设置为0来掩盖它。在动画,这个新单元似乎淡入和从集合视图的中心移动到右下角的最终位置。

![Specifying the initial attributes for an item appearing onscreen](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/custom_insert_animations_2x.png)

清单5显示了代码可以使用指定的初始属性插入单元从图5 - 3。该方法集的位置单元集合视图的中心,使其透明。布局对象将提供的最终位置和α单元作为正常布局过程的一部分。

`- (UICollectionViewLayoutAttributes *)initialLayoutAttributesForAppearingItemAtIndexPath:(NSIndexPath *)itemIndexPath {
   UICollectionViewLayoutAttributes* attributes = [self layoutAttributesForItemAtIndexPath:itemIndexPath];
   attributes.alpha = 0.0;
 
   CGSize size = [self collectionView].frame.size;
   attributes.center = CGPointMake(size.width / 2.0, size.height / 2.0);
   return attributes;
}`

> 清单5 - 2将动画所有细胞插入时,之前已经存在的三个单元格插入第四也从集合视图的中心开始移动。动画只有单元被插入,检查项的索引路径匹配项的索引路径传递到prepareForCollectionViewUpdates:方法,只有执行动画并且如果找到匹配。否则,返回调用返回的父类属性initialLayoutAttributesForAppearingItemAtIndexPath方法:。

处理的过程删除插入的过程相同,除了指定的最终属性而不是最初的属性。从前面的例子,如果你使用相同的属性,使用插入单元时,删除单元会导致它淡出而搬到集合视图的中心。有六个方法可用在UICollectionViewLayout中，单独的方法(用于初始和最终属性)项目,补充视图,和装饰的视图。

### 改善你的布局滚动体验
您的自定义布局对象可以影响的滚动行为集合视图创建一个更好的用户体验。scrolling-related触摸事件结束时,滚动视图决定最后的安息之地滚动内容基于当前速度和减速效果。当集合视图知道位置,它要求其布局对象如果位置应该修改通过调用其targetContentOffsetForProposedContentOffset:withScrollingVelocity:方法。因为它调用这个方法尽管底层内容仍然是移动,您的自定义布局会影响最后的休息点滚动内容。

图5 - 4演示了如何使用你的布局对象改变的滚动行为集合视图。假设集合视图抵消从(0,0)和用户开始刷动。滚动的集合视图计算自然会停止并提供价值作为“建议”内容偏移值。你的布局对象可能会改变该值以确保当滚动停止,一个项目集中在可见的范围的集合视图。这个新值成为目标内容偏移和你从targetContentOffsetForProposedContentOffset返回:withScrollingVelocity:方法。

![Changing the proposed content offset to a more appropriate value](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/custom_target_scroll_offset_2x.png)

### 建议实现您的自定义布局
这里有一些技巧和建议来实现您的自定义布局对象:

1. 考虑使用prepareLayout方法来创建和存储你以后需要UICollectionViewLayoutAttributes对象。集合视图将要求布局属性对象在某一时刻,所以在某些情况下是有意义的创建和存储它们。特别是如果对于那些经常改变你有一个相对较少的物品(几百)或实际的布局属性。
如果你的布局需要管理成千上万的项目,但是,你需要权衡缓存的好处和验算。为适应项目的布局变化很少,缓存通常定期消除了需要再计算复杂的布局信息。大量的固定大小的项目,它可能只是简单计算属性需求。经常和物品的属性变化,你可能会再计算所以在内存中缓存可能会占用额外的空间。

1. 避免子类化UICollectionView。集合视图已很少或根本没有自己的外表。相反,它把所有的观点从数据源对象推出了,并从布局对象布置相关的所有信息。如果你想把物品在三维空间中,正确的方法是实现一个自定义的布局设置每个单元的三维变换,适当的视图。

1. 没有调用visibleCells方法的UICollectionView layoutAttributesForElementsInRect:您的自定义布局对象的方法。项目定位的集合视图一无所知,除了布局对象告诉它。所以要求可见细胞只是将请求转发到您的布局对象。　　
你的布局对象应该知道项目在内容区域的位置和应该能够在任何时候返回这些物品的属性。在大多数情况下,它应该这样做的。在数量有限的情况下,布局对象可能依赖于数据源中的信息定位项目。例如,布局显示地图上的物品可能检索地图位置的每一项数据来源。