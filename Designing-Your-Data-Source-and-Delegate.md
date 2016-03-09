# 数据源和委托设计
每一个集合视图必须有一个数据源对象。数据源的对象是应用程序显示的内容。它可以是一个你的应用程序对象包含的数据模型,也可以是集合视图的视图控制器管理。数据源的唯一要求是它必须能够提供集合视图需要的信息,比如有多少项,哪些视图来显示时使用这些对象。　　　　
委托对象是一个可选的(但是推荐)对象管理方面相关的展示和互动的内容。虽然代表的主要工作是管理单元突出显示和选择,它可以扩展到提供额外的信息。例如,流动布局扩展了基本的委托行为定制布局标准,如单元的大小和它们之间的间距。

### 数据源管理内容
数据源对象的对象负责管理内容使用集合视图展示。数据源对象必须符合UICollectionViewDataSource协议,它定义了基本的行为和方法,你必须支持。数据源提供的工作集合视图需要回答下列问题: 　　　　
* 集合视图包含多少部分? 　　
* 对于一个给定的部分,一个部分包含多少项? 　　
* 对于一个给定的部分或物品,视图应该用于显示相应的内容?

部分和条目的基本组织原则是集合视图的内容。集合视图通常至少有一个部分可能包含更多。反过来,每个部分包含零个或多个项目。条目代表了主要内容你想要展示的部分,而这些物品部分组织成逻辑组。例如,应用程序在同一天可能使用照片部分代表单个相册的照片或一组照片。

集合视图是指使用NSIndexPath对象包含的数据。试图找到一个项目时,集合视图使用索引路径信息提供给它的布局对象。对于项目,索引路径包含一个部分号码和一个项目编号。补充和装饰视图,索引路径包含任何布局提供的值是对象。补充和装饰的视图取决于你的应用,尽管第一个索引数据源对应于一个特定的部分。这些视图的索引路径比意义更多的是关于识别,识别目前正在考虑什么样的看法。例如如果你有补充意见,为你创建页眉和页脚部分的流动布局,提供的相关信息索引路径是部分引用。
> 虽然标准索引路径支持多个水平,集合视图的单元只支持索引路径2级深的“部分”和“项目”参数,就像索引UITableView类路径。补充视图和装饰视图如果必要可以有更多复杂路径索引。元素的索引路径> 1是解释为对应部分第一索引指定的路径。传统上,只有第二个指数是必要的,但补充和装饰的视图并不局限于只有两个。牢记这一点在设计你的数据源时。

不管你怎么安排和项目数据对象的部分,这些部分的可视化表示,项目仍由布局对象决定。不同的布局对象可能存在部分和项目数据非常不同,如图2 - 1所示。在这个图中,流动布局对象安排下面的部分与每个连续的垂直部分。一个自定义的布局可以在非线性安排位置的部分,再次证明从实际数据布局的分离。

![布局对象的部分安排根据安排](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/cv_layout_sections_2x.png)

### 设计数据对象

一个有效的数据源使用章节和项目来帮助组织它的底层数据对象。组织你的数据分成几个部分,项目使它更容易实现数据源方法。经常因为数据源方法,你要确保这些方法的实现能够尽快检索数据。　　　　
一个简单的解决方案(但肯定不是唯一的解决方案)是您的数据源使用一组嵌套数组,如图2 - 2所示。在这个配置中,一个顶级数组包含一个或多个数组表示的部分数据来源。数组然后每个部分包含数据项的部分。找到一个项目在一个章节是检索其部分数组的中间过程,然后是检索项的数组。这种安排使得它易于管理中等大小的集合并且满足检索单个项目的需求。

![安排数据对象使用嵌套的数组](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/ds_data_object_layout_2x.png)

设计数据结构时,你可以从一组简单的数组和根据需要改成一个更高效的结构。一般来说,你的数据对象不应该成为一个性能瓶颈。集合视图通常访问数据源只计算总共有多少对象并获取当前屏幕视图元素。如果布局对象只依赖从您的数据对象获得数据,性能可能受到严重冲击,尤其当数据源包含成千上万的对象。

### 告诉集合视图关于你的内容
问你的数据源集合视图的它包含多少部分和每个部分包含多少项。集合视图要求您的数据源提供这些信息当发生下列行为: 　　　　
> 第一次的集合视图显示。　　
> 你指定一个不同的数据源对象集合视图。　　
> 您显式地调用集合视图的reloadData方法。　　
> 集合视图委托执行块使用performBatchUpdates:完成:或任何的举动,插入或删除的方法。

你提供的数量部分使用numberOfSectionsInCollectionView:方法,和物品的数量在每个部分使用collectionView:numberOfItemsInSection:方法。你必须实现collectionView:numberOfItemsInSection:方法,但是如果你的集合视图只有一个部分,实现numberOfSectionsInCollectionView:方法是可选的。这两种方法返回整数的值与相应的信息。

如果你实现数据源如图2 - 2所示,您的数据源方法的实现可以是简单的,如清单2所示。在这段代码中,_data变量是一个自定义成员变量的数据来源的顶级数组存储部分。获取数组的计算收益率的部分。获得的数子阵的收益率的项目数量部分。(当然,您自己的代码应该做任何错误检查是必要的,以确保返回的值是有效的)。

`- (NSInteger)numberOfSectionsInCollectionView:(UICollectionView*)collectionView {
    // _data is a class member variable that contains one array per section.
    return [_data count];
}
 
- (NSInteger)collectionView:(UICollectionView*)collectionView numberOfItemsInSection:(NSInteger)section {
    NSArray* sectionArray = [_data objectAtIndex:section];
    return [sectionArray count];
}
`

### 配置单元和补充视图
数据来源的另一个重要的任务是提供的视图集合视图用于显示您的内容。集合视图不跟踪你的应用程序的内容。它只是需要你给它视图和当前的布局信息适用于他们。因此,所有视图显示都是你的责任。　　　　

数据来源报告后多少部分,项目管理,集合视图要求布局对象提供布局属性集合视图的内容。在某种程度上,集合视图要求布局对象提供的列表元素在一个特定的矩形(通常这是可见的矩形)。集合视图使用该列表来问问你的数据源对应的单元和补充视图。提供这些单元和补充视图,代码必须做到以下几点:

> 嵌入你的故事板模板细胞和视图文件。(另外,注册一个类或nib文件为每个类型的支持细胞或视图)。　　

> 在您的数据源,出列并配置适当的单元或视图时问。

确保单元和辅助视图是可用的最有效的方式,创建这些对象的集合视图承担责任。每个集合视图维护的内部队列当前未使用的单元和补充视图。而不是自己创建对象,只是要求集合视图为您提供你想要的视图。如果等待重用队列,集合视图准备它,并很快将它返回给你。如果没有等待,集合视图使用注册类或nib文件来创建一个新的和返回给你。因此,每次你要求单元或视图中,总是一个获得一个现成等待的对象。

重用标识符可以注册多个类型的单元和多种类型的补充视图。重用标识符是一个字符串,用来区分注册单元和视图类型。字符串相关的内容,您的数据源对象。但要求视图或细胞时,您可以使用所提供的索引路径,以确定您可能希望哪些类型的视图或单元,然后通过适当的标识符出列方法重用。

### 注册你的单元和补充视图
您可以配置的单元和视图集合视图以编程方式或在你的应用的故事板文件中。

在你的故事板配置单元和视图。当配置单元在故事板和补充意见,你通过拖动物品到集合视图和配置。这将创建一个集合视图之间的关系和相应的细胞或视图。　　　　
> 单元,拖动对象库的集合视图单元并把它放在你的集合视图。设置自定义类和可重用视图标识符集合你的单元适当的值。　

> 补充视图,拖一组可重用的视图的对象库并把它放在你的集合视图中。设置自定义类和收集可重用视图标识符为适当的值。

配置单元编程。使用registerClass:forCellWithReuseIdentifier:或registerNib:forCellWithReuseIdentifier:方法把你的手机和一个复用标识符。你可能会调用这些方法作为父视图控制器的初始化过程的一部分。　　　　
通过编程方式配置补充意见。使用registerClass:forSupplementaryViewOfKind:withReuseIdentifier:或registerNib:forSupplementaryViewOfKind:withReuseIdentifier:方法把各种观点和重用标识符。你可能会调用这些方法作为父视图控制器的初始化过程的一部分。

虽然你注册单元只使用一个复用标识符,补充视图要求您指定一个额外的标识符称为一种字符串。每个布局对象负责定义它支持的补充意见。例如,UICollectionViewFlowLayout类支持两种类型的补充视图:一部分标题视图和一个页脚部分视图。识别这两种类型的视图,它定义了字符串常量UICollectionElementKindSectionHeader UICollectionElementKindSectionFooter。在布局中,布局对象包括字符串与其他布局属性视图类型。集合视图,然后将信息传递给你的数据来源。数据源然后使用字符串类型和标识符来决定哪些视图对象重用出列并返回。

> 如果你实现自己的自定义布局,负责定义您的布局支持的补充意见。布局可以支持任意数量的补充意见,每个都有自己的类型字符串。关于定义定制布局的更多信息,请参见[自定义布局](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CreatingCustomLayouts/CreatingCustomLayouts.html#//apple_ref/doc/uid/TP40012334-CH5-SW1)。

登记是一次性事件,必须在你尝试之前出列任何单元或视图。你注册之后,您可以根据需要出列尽可能多的单元或视图不需要再次对准他们。这不是建议您更改注册信息后处理一个或多个项目。最好是登记你的单元和视图,就方便多了。

### 出队和配置单元和视图
数据源对象负责提供单元和视图当涉及他们的集合视图。为此UICollectionViewDataSource协议包含两个方法:collectionView:cellForItemAtIndexPath:collectionView:viewForSupplementaryElementOfKind:didselectrowatindexpath:。因为单元是一个必需的元素集合视图,您的数据源必须实现collectionView:cellForItemAtIndexPath:方法,但collectionView:viewForSupplementaryElementOfKind:didselectrowatindexpath:方法是可选的,并且依赖于类型的布局。在这两种情况下,您的实现这些方法遵循一个非常简单的模式:

* 出队适当类型的单元或视图使用dequeueReusableCellWithReuseIdentifier:forIndexPath:dequeueReusableSupplementaryViewOfKind:withReuseIdentifier:forIndexPath:方法。　　
* 配置视图使用索引路径指定的数据。　　
* 返回查看。

出队过程是为了减轻你的责任,你不用去创建一个单元或视图。只要你注册一个单元或视图之前,出队方法保证永远不会返回nil。如果没有给定类型的单元或视图重用队列,出队的方法是创建一个使用故事板或者使用类或nib文件你注册过的。

出列过程的细胞回到你应该处于原始状态,可以配置了新的数据。必须创建一个细胞或视图,出列过程创建和初始化使用正常的过程,通过加载视图从故事板或nib文件或通过创建一个新的实例并使用initWithFrame:初始化方法。相比之下,一个项目不是从头开始创建的,但不是从重用检索队列可能已经包含数据从先前的使用。在这种情况下,出列方法调用prepareForReuse方法的项目给它一个机会返回到原始状态。当你实现一个自定义单元或视图类,您可以覆盖这个方法重置属性的默认值和执行任何额外的清理。


您的数据源出列视图之后,它配置视图的新数据。您可以使用索引路径传递到数据源的方法来定位适当的数据对象,然后应用对象的数据视图。配置视图后,从你的方法,你返回它。清单2显示了一个简单的例子,如何配置一个单元。单元出队后,单元的自定义设置的方法标签使用的信息然后返回单元的位置。

`- (UICollectionViewCell *)collectionView:(UICollectionView *)collectionView
                  cellForItemAtIndexPath:(NSIndexPath *)indexPath {
   MyCustomCell* newCell = [self.collectionView dequeueReusableCellWithReuseIdentifier:MyCellID
                                                                          forIndexPath:indexPath];
 
   newCell.cellLabel.text = [NSString stringWithFormat:@"Section:%d, Item:%d", indexPath.section, indexPath.item];
   return newCell;
}`

注意:当从数据源返回的视图,总是返回一个有效的视图。返回nil,即使因为某些原因的观点要求不应该显示,导致断言和应用程序终止,因为布局对象预计有效视图将返回的这些方法。

### 插入、删除和移动部分和条目
插入、删除或移动一个部分或项目,遵循这些步骤: 　　　　
* 更新数据源对象中的数据。　　
* 调用适当的方法的集合视图插入或删除部分或项目。　　

关键是你更新数据源之前通知任何更改的集合视图。假设您的数据源集合视图方法包含当前正确的数据。如果没有,集合视图可能会收到错误的项目从您的数据源或要求项目但是不崩溃你的应用。

当你添加、删除或移动一个项目以编程方式,集合视图的方法自动创建动画,以反映更改。如果你想激活多个一起变化,不过,你必须执行所有插入、删除或移动电话在一个块的块并通过performBatchUpdates:完成:方法。然后批量更新过程的同时你所有的变化,你可以自由组合调用插入、删除或移动项目在同一块。

清单2 - 3显示了一个简单的例子,如何执行批量更新删除当前选中的项。块传递到performBatchUpdates:完成:方法首先调用一个自定义的方法来更新数据源。然后讲述了集合视图删除项目。更新块和块完成您提供同步执行。

`[self.collectionView performBatchUpdates:^{
   NSArray* itemPaths = [self.collectionView indexPathsForSelectedItems];
 
   // Delete the items from the data source.
   [self deleteItemsFromDataSourceAtIndexPaths:itemPaths];
 
   // Now delete the items from the collection view.
   [self.collectionView deleteItemsAtIndexPaths:tempArray];
} completion:nil];
`

### 管理负责选择和视觉亮点
集合视图默认支持单项选择,可以配置为支持多种条目选择或选择禁用。集合视图检测阀门内部的界限,并相应地强调或选择相应的单元。在大多数情况下,集合视图修改只有一个单元的性质表明它被选中或者突出;它不改变单元的视觉外观,只有一个例外。如果一个细胞的selectedBackgroundView属性包含一个有效的视图,当单元集合视图显示视图或选择突出显示。

清单2 - 4所示的代码可以被纳入你的实现一个自定义集合视图单元促进改变外表的强调和选择状态。单元backgroundView永远是默认视图当单元首次加载时,单元不突出或不选择。selectedBackgroundView属性替换默认的背景视图时单元或选择突出显示。在这种情况下,单元格的背景颜色会由红色变为白色当选择或突出显示。

`UIView* backgroundView = [[UIView alloc] initWithFrame:self.bounds];
backgroundView.backgroundColor = [UIColor redColor];
self.backgroundView = backgroundView;
 
UIView* selectedBGView = [[UIView alloc] initWithFrame:self.bounds];
selectedBGView.backgroundColor = [UIColor whiteColor];
self.selectedBackgroundView = selectedBGView;`

集合视图的委托为集合视图提供了以下方法来促进高亮显示和选择:

[collectionView:shouldSelectItemAtIndexPath:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewDelegate_protocol/index.html#//apple_ref/occ/intfm/UICollectionViewDelegate/collectionView:shouldSelectItemAtIndexPath:)

[collectionView:shouldDeselectItemAtIndexPath:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewDelegate_protocol/index.html#//apple_ref/occ/intfm/UICollectionViewDelegate/collectionView:shouldDeselectItemAtIndexPath:)

[collectionView:didSelectItemAtIndexPath:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewDelegate_protocol/index.html#//apple_ref/occ/intfm/UICollectionViewDelegate/collectionView:didSelectItemAtIndexPath:)

[collectionView:didDeselectItemAtIndexPath:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewDelegate_protocol/index.html#//apple_ref/occ/intfm/UICollectionViewDelegate/collectionView:didDeselectItemAtIndexPath:)


[collectionView:shouldHighlightItemAtIndexPath:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewDelegate_protocol/index.html#//apple_ref/occ/intfm/UICollectionViewDelegate/collectionView:shouldHighlightItemAtIndexPath:)

[collectionView:didHighlightItemAtIndexPath:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewDelegate_protocol/index.html#//apple_ref/occ/intfm/UICollectionViewDelegate/collectionView:didHighlightItemAtIndexPath:)

[collectionView:didUnhighlightItemAtIndexPath:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewDelegate_protocol/index.html#//apple_ref/occ/intfm/UICollectionViewDelegate/collectionView:didUnhighlightItemAtIndexPath:)

这些方法为您提供许多机会来调整突出显示/选择后果的集合视图所需的精确规格。　　　　

举个例子,如果你喜欢画自己单元的选择状态,你可以离开selectedBackgroundView属性设置为零,并应用任何视觉改变单元使用您的委托对象。您将应用的视觉变化collectionView:didSelectItemAtIndexPath::方法和删除它们collectionView:didDeselectItemAtIndexPath:方法。　　　　

如果你喜欢自己画高亮状态,您可以重写collectionView:didHighlightItemAtIndexPath:collectionView:didUnhighlightItemAtIndexPath:委托方法,使用它们来应用你的亮点。如果你还在selectedBackgroundView属性指定一个视图,你应该让你的修改内容的单元,以确保你的视图是可视的。清单2 - 5显示了一个简单的方式改变突出使用内容视图的背景颜色。

`- (void)collectionView:(UICollectionView *)colView didHighlightItemAtIndexPath:(NSIndexPath *)indexPath {
    UICollectionViewCell* cell = [colView cellForItemAtIndexPath:indexPath];
    cell.contentView.backgroundColor = [UIColor blueColor];
}
 
- (void)collectionView:(UICollectionView *)colView didUnhighlightItemAtIndexPath:(NSIndexPath *)indexPath {
    UICollectionViewCell* cell = [colView cellForItemAtIndexPath:indexPath];
    cell.contentView.backgroundColor = nil;
}`

之间有一个微妙但重要的区别单元高亮状态,选中状态。高亮显示的状态是一种过渡状态,您可以使用可见突出应用于单元,而用户的手指仍在触摸设备。这种状态只在集合视图设置为YES单元跟踪触摸事件。当触摸事件停止,高亮显示的状态没有返回值。相比之下,只选中的状态改变ended-specifically一系列触摸事件之后,当这些触摸事件表明,用户试图选择单元。

图2 - 3展示了一系列步骤发生在用户触摸一个未经选择的单元。最初的代表事件导致集合视图改变细胞的高亮状态不错,尽管这样做并不会自动改变单元的外观。如果最后的润色事件发生在单元中,高亮显示的状态回到没有和集合视图更改所选国家是的。当用户选中的状态变化,集合视图显示了视图单元selectedBackgroundView属性,但这是唯一的视觉变化的集合视图。其他视觉变化必须由你的委托对象来执行。

![Tracking touches in a cell](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/cell_selection_semantics_2x.png)

用户是否选择或取消选择一个单元,单元的选中状态总是改变的最后一件事。选择单元总是在改变单元的结果首先是高亮状态。只有利用序列结束后和任何亮点应用序列中移除,并选中状态细胞的变化。在设计你的单元时,你应该确保你突出的视觉外观和选中状态早意想不到的方式时并不冲突。

### 显示单元格编辑菜单
当用户执行一个细胞long-tap姿态,集合视图试图显示单元格的编辑菜单。编辑菜单中可用于剪切、复制、粘贴的细胞集合视图。之前,必须满足几个条件编辑菜单可以显示: 　　　　

* 委托必须实现所有三种方法相关处理措施:

[collectionView:shouldShowMenuForItemAtIndexPath:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewDelegate_protocol/index.html#//apple_ref/occ/intfm/UICollectionViewDelegate/collectionView:shouldShowMenuForItemAtIndexPath:)

[collectionView:canPerformAction:forItemAtIndexPath:withSender:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewDelegate_protocol/index.html#//apple_ref/occ/intfm/UICollectionViewDelegate/collectionView:canPerformAction:forItemAtIndexPath:withSender:)

[collectionView:performAction:forItemAtIndexPath:withSender:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewDelegate_protocol/index.html#//apple_ref/occ/intfm/UICollectionViewDelegate/collectionView:performAction:forItemAtIndexPath:withSender:)

* collectionView:shouldShowMenuForItemAtIndexPath:表示细胞的方法必须返回YES。　　

* collectionView:canPerformAction:forItemAtIndexPath:withSender:方法必须返回YES的至少一个所需的行动。集合视图支持以下操作: 　

切: 　　　　

复制: 　　　　

粘贴:

如果这些条件都得到满足,用户选择一个动作从菜单中,集合视图调用委托的collectionView:performAction:forItemAtIndexPath:withSender:方法执行行动显示项。　　　　
清单2 - 6显示了如何防止一个菜单项出现。在这个例子中,collectionView:canPerformAction:forItemAtIndexPath:withSender:方法阻止削减菜单项出现在编辑菜单。它使用户可以复制粘贴内容,同时这样用户可以插入内容。

`- (BOOL)collectionView:(UICollectionView *)collectionView
        canPerformAction:(SEL)action
        forItemAtIndexPath:(NSIndexPath *)indexPath
        withSender:(id)sender {
   // Support only copying and pasting of cells.
   if ([NSStringFromSelector(action) isEqualToString:@"copy:"]
      || [NSStringFromSelector(action) isEqualToString:@"paste:"])
      return YES;
 
   // Prevent all other actions.
   return NO;
}`

在使用调色板命令的更多信息,见[文本iOS编程指南](https://developer.apple.com/library/ios/documentation/StringsTextFonts/Conceptual/TextAndWebiPhoneOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40009542)。


### 布局之间的过渡
布局之间的过渡的最简单的方法是使用setCollectionViewLayout:动画:方法。然而,如果你需要控制过渡或想要互动,使用UICollectionViewTransitionLayout对象。

UICollectionViewTransitionLayout类是一种特殊类型的布局,安装集合视图的布局对象当过渡到一个新的布局。具有过渡的布局对象,你可以遵循非线性对象路径,使用一个不同的时间算法,根据传入的触摸事件或移动。标准的类提供了一个线性过渡到一个新的布局,但像UICollectionViewLayout类,UICollectionViewTransitionLayout类可以派生子类来创建任何预期的效果。在这一过程中,你需要实现相同的方法在创建一个自定义布局和让你实现适应来自用户的输入,通常从一个手势识别器。关于创建自定义布局对象的更多信息,请参见创建自定义布局。

UICollectionViewLayout类提供了一些方法来跟踪布局之间的过渡。UICollectionViewTransitionLayout对象跟踪完成过渡通过transitionProgress财产。发生转变,代码定期更新这个属性指示完成比例的过渡。例如,使用像手势识别器UICollectionViewTransitionLayout类与对象,您可以使用布局之间的过渡,允许您创建互动转变。,如果您实现一个自定义布局过渡对象,UICollectionViewTransitionLayout类提供了两个方法来跟踪值有关你的布局:updateValue:forAnimatedKey:valueForAnimatedKey:方法。这些方法跟踪特殊的浮点值,您可以设置和改变过渡期间布局重要的信息交流。例如,如果您使用缩放手势布局之间的转换,您可以使用这些方法来告诉过渡布局对象在视图从一个偏移到另一个。

步骤包括UICollectionViewTransitionLayout对象在应用程序如下: 　　　　
* 创建一个标准类或您自己的自定义类的实例使用initWithCurrentLayout:nextLayout:方法。　　
 
* 沟通进展定期修改transitionProgress过渡的性质。不要忘记使用集合视图布局的invalidateLayout方法失效后改变过渡的进展。　　

* 实现collectionView:transitionLayoutForOldLayout:newLayout:方法集合视图的委托和返回你的转型布局对象。　　

* 有选择地修改值布局使用updateValue:forAnimatedKey:方法表明改变布局对象相关的值。在本例中为0稳定值。