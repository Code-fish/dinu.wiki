Welcome to the dinu wiki!
### 官方文档翻译
The UISearchController class defines an interface that manages the presentation of a search bar in concert with （和...呼应，与...保持一致）the search results controller’s content. The search results controller, a UIViewController object specified by the searchResultsController property, manages the results of the search.
*  UISearchController定义了一个接口————管理搜索框的和搜索的结果保持一致。
*  搜索结果控制器searchResultsController管理搜索的结果  父类是UIViewController

#### Search Controller初始化
`init(searchResultsController searchResultsController: UIViewController?)`

**Parameters**
searchResultsController	 The UIViewController object that manages the search results.
参数是任何管理搜索结果的UIViewController

**Return Value**
A search controller initialized with the given search results controller.
输出结果的搜索控制器

**Discussion**
Set the searchResultsController parameter to nil to display the search results in the same view that you are searching.

#### Search Controller配置
##### active 搜索接口当前状态

**Declaration**
`var active: Bool`
**Discussion**
用户点击搜索框，默认会自动显示搜索结果。你可以设置该属性强制要求显示搜索结果，就算用户没有点击搜索框
When the user clicks in the search field of a managed search bar, the search display controller automatically displays the search interface. You can use this property to force the search interface to appear even if the user has not clicked in the search field.

Setting this property to YES performs a default presentation of the search controller appropriate for how the controller is configured. Implement the presentSearchController: method if the default presentation is not adequate for your purposes. The default is NO.

##### delegate代理
`weak var delegate: UISearchControllerDelegate?`
##### dimsBackgroundDuringPresentation 
搜索时背景是否置灰，如果列表和搜索结果展示用同一个列表，就不要置灰,Set to NO,否则报错
Determines whether the underlying content is dimmed during a search.
Declaration
`var dimsBackgroundDuringPresentation: Bool`
Discussion
Set this property to NO if you are presenting the display results in the same view that you are searching. The default is YES.

##### hidesNavigationBarDuringPresentation 搜索时是否隐藏导航栏
`var hidesNavigationBarDuringPresentation: Bool`

##### searchBar搜索框 ，自定义的时候用
`var searchBar: UISearchBar { get }`
To create a custom UISearchBar, subclass the UISearchController class and return your custom object.

##### searchResultsController 搜索结果控制器
`var searchResultsController: UIViewController? { get }`
The view controller that manages the results of the search. (read-only)

##### searchResultsUpdater  响应searchResultsController 搜索结果的更新
`weak var searchResultsUpdater: UISearchResultsUpdating?`
The object contained by the searchResultsUpdater property is often the view controller that is set during initialization. If you want to create your own updater object, set it to this property.


### Debug信息记录
> Attempting to load the view of a view controller while it is deallocating is not allowed and may result in undefined behavior 

问题原因：UISearchController's view has to be removed from its superview before deallocate. (guess it is a bug)

参考链接：http://stackoverflow.com/questions/32282401/attempting-to-load-the-view-of-a-view-controller-while-it-is-deallocating-uis

> exception 'NSInvalidArgumentException', reason: 'Can't use in/contains operator with collection 

问题：



### 备课
开场：在iOS应用中，其中一项重要的功能就是搜索功能，今天我们要学习的内容通过使用UISearchBar和UISearchBarDelegate给列表添加搜索功能。

UISearchBar
UISearchBar类实现了一个基于本文框的搜索控制器，它提供了文本输入框，搜索按钮，书签按钮和一个取消按钮。
但UISearchBar并不执行搜索任务，所有的方法都是通过UISearchBarDelegate 协议来实现的，比如：文本框获取焦点了，按钮被按了，是否需要隐藏取消按钮什么的 

UISearchBarDelegate
UISearchBarDelegate协议为UISearchBar的功能提供可选的实现方法。
UISearchBar 在用户界面上绘制一个文本搜素框，但知道在点击的情况下才进行响应。
至少，这个协议是要能展示搜索的结果，不是吗？


步骤：
* Create a single view application
* 拖一个tableview到viewcontroller,设置cell的identifier为cell
* 嵌入到导航控制器Select Editor > Embed In > Navigation Controller.
* 把tablewview IBOUT至代码中，命名为myTableView。这个过程相当于创建了一个TableView类型的对象。就把视图和代码联系起来，通过代码来控制视图的行为，比如：tableview最常见的行为加载数据
* 引入tableview的datasource和delegate的协议（这里才有tableview封装的方法）
* 在viewDidload()中进行协议绑定

> /* Setup delegates */
> tableView.delegate = self
> tableView.dataSource = self
> searchBar.delegate = self

* 准备一个数组，让tableview来加载  tableArray:[]
* 再准备一个数组，存放搜索的结果，然后使用researchDisplay来展示 filterArray:[]
*  









