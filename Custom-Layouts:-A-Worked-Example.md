# 自定义布局:一个活生生的例子
创建一个自定义集合视图布局是简单和直接的需求,但是这个过程的实现细节可能会有所不同。你的布局必须为每个视图集合视图生产布局属性包含的对象。创建这些属性的顺序取决于应用程序的性质。集合视图,成千上万的房屋项目,计算和缓存布局属性前期是一个耗时的过程,因此更有意义创建属性只有当请求为一个特定的项目。用更少的物品,为应用程序计算布局信息一旦和缓存引用每当属性请求应用程序可以节省很多不必要的重新计算。工作的例子在这一章属于第二类。

记住,绝不是所提供的示例代码创建一个自定义布局的方法。在你开始创建您的自定义布局之前,花时间设计出一个实现结构,最重要的意义是使你的应用程序获得最佳性能。概念性概述布局定制过程,看[Creating Custom Layouts](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CreatingCustomLayouts/CreatingCustomLayouts.html#//apple_ref/doc/uid/TP40012334-CH5-SW1)。

因为这一章提出了自定义布局实现一个特定的顺序,跟随的例子从上到下具体实现目标。本章重点是创建一个自定义的布局,而不是实现一个完整的应用。因此,用来创建视图和控制器的实现最终产品不提供。布局使用自定义集合视图细胞作为细胞和一个自定义视图用于创建线连接单元。创建自定义单元集合视图和视图,以及要求使用一个集合视图,都包含在先前的章节。回顾这一信息,查看数据源集合视图的基本知识和设计和委托。

### 概念
这个工作示例的目的是实现一个自定义布局显示hierarchichal树的信息,如图如图6 - 1所示。紧随其后的是一个例子提供了代码片段的解释的代码,以及在定制过程你已经达到了。每个部分的集合视图是一个级别的深度为树:0只包含部分NSObject单元。第一节包含所有的孩子NSObject的单元。第二部分包含的所有单元的孩子,等等。每个单元都是一个定制的单元,与一个标签相关的类名称,以及单元之间的连接是互补的视图。因为连接器视图类必须确定有多少连接,它需要访问我们的数据源中的数据。实现这些连接,因此它是有意义的补充并且不是装饰视图。

![Class hierarchy](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/example_final_screen_2x.png)

### 初始化
创建一个自定义布局的第一步是创建子类UICollectionViewLayout类。这样做提供了必要的基础来构建一个定制的布局。　　　　

对于这个示例,一个自定义的协议是必要的通知布局的某些物品之间的间距。如果特定项目需要额外的属性信息的数据源,最好为一个自定义的布局,而不是实现一个协议发起一个直接连接到数据源。你的布局更加健壮和可重用;它不会被连接到一个特定的数据源反而会回应任何对象实现它的协议。　　　　

清单6 - 1显示了所需的代码自定义布局的头文件。现在,任何类实现MyCustomProtocol协议可以使用自定义布局,和类的布局可以查询所需要的信息。

`@interface MyCustomLayout : UICollectionViewLayout
@property (nonatomic, weak) id<MyCustomProtocol> customDataSource;
@end`

接下来,因为物品的数量集合视图将管理相对较低,只要集合视图问到自定义布局利用缓存系统来存储它生成的布局属性在准备布局然后检索这些存储值。清单6显示了三个私有属性我们布局需要维护和init方法。layoutInformation字典所有的布局属性集合视图中的所有类型的观点,和maxNumRows财产跟踪多少行需要填充的我们的树的最高列。插入对象控制单元间间距和用于设置视图和内容的帧的大小。前两个属性的值设置在准备布局,但插入对象应该设置使用init方法。在这种情况下,INSET_TOP,INSET_LEFT、INSET_BOTTOM INSET_RIGHT定义为每个参数为引用常量。

`@interface MyCustomLayout()
 
@property (nonatomic) NSDictionary *layoutInformation;
@property (nonatomic) NSInteger maxNumRows;
@property (nonatomic) UIEdgeInsets insets;
 
@end
 
-(id)init {
    if(self = [super init]) {
        self.insets = UIEdgeInsetsMake(INSET_TOP, INSET_LEFT, INSET_BOTTOM, INSET_RIGHT);
    }
    return self;
}`

这个自定义布局的最后一步是创建自定义布局属性。虽然这一步并不总是必要的,在这种情况下,当细胞被放置,代码需要访问索引路径当前单元格的孩子,这样孩子们可以调节单元的框架来匹配他们的父母。所以子类化UICollectionViewLayoutAttributes数组来存储单元的孩子提供这一信息。你创建UICollectionViewLayoutAttributes子类,在头文件中添加以下代码:

`@property (nonatomic) NSArray *children;`

正如在UICollectionViewLayoutAttributes类引用子类化布局属性要求您覆盖继承isEqual所说明:方法在iOS 7和以后。为更多信息[UICollectionViewLayoutAttributes Class Reference](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewLayoutAttributes_class/index.html#//apple_ref/doc/uid/TP40012183)　　　　

实现isEqual:方法在这种情况下很简单,因为只有一个字段比较儿童数组的内容。如果两个布局属性的数组对象匹配,然后他们必须相等,因为孩子们只能属于一个类。清单6展示了实现isEqual:方法。

`-(BOOL)isEqual:(id)object {
    MyCustomAttributes *otherAttributes = (MyCustomAttributes *)object;
    if ([self.children isEqualToArray:otherAttributes.children]) {
        return [super isEqual:object];
    }
    return NO;
}`

记得包含头文件的自定义布局属性自定义布局文件。　　　

此时在这个过程中,您已经准备好开始实施的主要部分奠定了基础去自定义布局。

### 准备的布局
既然所有必要的组件已经被初始化,你可以准备布局。首先集合视图布局过程中调用prepareLayout方法。在这个例子中,prepareLayout方法用于实例化所有的布局属性对象集合视图中的每个视图,然后缓存这些属性在我们layoutInformation词典以备后用。prepareLayout方法的更多信息,请参阅布局做准备。

### 创建布局属性
示例实现prepareLayout方法分为两个部分。图6 - 2显示了上半年的目标的方法。代码遍历每一个单元,如果单元的孩子,那些孩子父母单元有关。图中可以看到,这个过程是对每一个单元,包括其他父类单元的孩子单元。

![Connecting parent and child index paths](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/layout_process_2x.png)

清单6显示了上半prepareLayout方法的实现。开始时两个可变字典初始化的代码缓存机制的基础形式。第一,layoutInformation,当地相当于layoutInformation属性。创建一个本地可变复制允许实例变量是不可变的,有意义的自定义布局的实现,因为布局属性不应该修改prepareLayout方法完成后运行。代码然后遍历每个部分在增加订单,然后在每一项在每个部分中创建属性的每一个单元。自定义方法attributesWithChildrenForIndexPath:返回自定义布局属性的实例,与孩子们属性填充项的索引路径的孩子在当前索引路径。然后存储在本地cellInformation属性对象字典索引路径作为键。这个最初的通过所有的项目允许代码设置每个项目前的孩子设置项的框架。

`- (void)prepareLayout {
    NSMutableDictionary *layoutInformation = [NSMutableDictionary dictionary];
    NSMutableDictionary *cellInformation = [NSMutableDictionary dictionary];
    NSIndexPath *indexPath;
    NSInteger numSections = [self.collectionView numberOfSections;]
    for(NSInteger section = 0; section < numSections; section++){
        NSInteger numItems = [self.collectionView numberOfItemsInSection:section];
        for(NSInteger item = 0; item < numItems; item++){
            indexPath = [NSIndexPath indexPathForItem:item inSection:section];
            MyCustomAttributes *attributes =
            [self attributesWithChildrenAtIndexPath:indexPath];
            [cellInformation setObject:attributes forKey:indexPath];
        }
    }
    //end of first section
`

### 存储布局属性
图6描述了过程,发生在下半prepareLayout树层次结构的方法是建立从最后一排到第一。这种方法乍一看起来奇怪,但这是一个聪明的方式消除复杂性参与调节单元的儿童对象。因为儿童的帧单元需要匹配与他们的父母,因为单元之间的空间在行间的基础上取决于有多少孩子一个单元(包括多少个孩子每个孩子单元等等),你想要设置坐标系设置之前父母的孩子的。通过这种方式,孩子单元和它的所有孩子的单元可以调整以匹配他们的整体父母的单元。

在步骤1中,最后一列的单元已经按顺序放置。在步骤2中,布局是确定第二列的框架。在本专栏中,单元可以按顺序列出了因为没有单元有一个以上的孩子。然而,绿色单元的框架必须调整与其母单元,这是转移了一个空间。在最后一步中,第一列单元被放置。前三个单元的第二列第一个单元格的孩子在第一列,所以细胞在第一列第一个单元格后转移。在这种情况下,没有必要这样做,因为这两个单元后,第一次没有自己的孩子,但布局对象不是足够聪明,知道这一点。相反,它总是调整空间,以防任何单元后,孩子也有自己的孩子。绿色的单元已经转移匹配他们的父母。

![The framing process](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Art/worked_example_2x.png)

清单6显示了下半prepareLayout方法,每个项目设置的框架。评论数以及下几行代码对应编号的解释后发现这些代码。

`    //continuation of prepareLayout implementation
    for(NSInteger section = numSections - 1; section >= 0; section—-){
        NSInteger numItems = [self.collectionView numberOfItemsInSection:section];
        NSInteger totalHeight = 0;
        for(NSInteger item = 0; item < numItems; item++){
            indexPath = [NSIndexPath indexPathForItem:item inSection:section];
            MyCustomAttributes *attributes = [cellInfo objectForKey:indexPath]; // 1
            attributes.frame = [self frameForCellAtIndexPath:indexPath
                                withHeight:totalHeight];
            [self adjustFramesOfChildrenAndConnectorsForClassAtIndexPath:indexPath]; // 2
            cellInfo[indexPath] = attributes;
            totalHeight += [self.customDataSource
                            numRowsForClassAndChildrenAtIndexPath:indexPath]; // 3
        }
        if(section == 0){
            self.maxNumRows = totalHeight; // 4
        }
    }
    [layoutInformation setObject:cellInformation forKey:@"MyCellKind"]; // 5
    self.layoutInformation = layoutInformation
}`

在清单6中,代码遍历部分按照降序排列,构建树从后面到前面。totalHeight变量跟踪多少行当前项需要。这个实现追踪间隔,仅仅留下空间低于单元有孩子这样两个单元的孩子不会重叠,totalHeight变量可以帮助做到这一点。代码实现这个按照以下顺序:、

1. 布局属性中创建我们的第一个通过检索数据从本地词典前单元的框架集。
1. 自定义adjustFramesOfChildrenAndConnectorsForClassAtIndexPath:方法递归地调整帧的所有单元的孩子和孙子等等与单元的框架。
1. 后将调整属性字典,totalHeight变量调整以反映下一项框架需要的地方。这就是利用自定义协议的代码。无论对象实现协议需要实现numRowsForClassAndChildrenAtIndexPath:方法,该方法返回多少行每个类需要占用多少个孩子。
1. maxNumRows属性(后来需要设置内容大小)被设置为0的总高度。列与最长的高度总是0,部分具有高度调整为所有的孩子在树上,因为这个实现不包括智能空间调整。
1. 方法总结了字典的所有细胞属性插入本地layoutInformation字典唯一字符串标识符作为其关键。

本词典使用插入字符串标识符在最后一步是其余部分中使用自定义布局为单元获取正确的属性。这是变得更加重要的补充的观点进一步发挥作用的例子。

### 提供内容的大小
在准备布局,代码集的价值maxNumRows的行数的最大的部分布局。此信息可用于设置大小适当的内容,这是下一步布局过程。清单6尺6寸的大展示了collectionViewContentSize实现交手。它依赖于常量ITEM_WIDTH ITEM_HEIGHT,大概是全局应用程序(例如,他们需要在自定义单元实现正确尺寸电池标签)。

`- (CGSize)collectionViewContentSize {
    CGFloat width = self.collectionView.numberOfSections * (ITEM_WIDTH + self.insets.left + self.insets.right);
    CGFloat height = self.maxNumRows * (ITEM_HEIGHT + _insets.top + _insets.bottom);
    return CGSizeMake(width, height);
}
`
