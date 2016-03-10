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

