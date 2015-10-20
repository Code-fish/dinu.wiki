Welcome to the dinu wiki!
### 官方文档翻译
The UISearchController class defines an interface that manages the presentation of a search bar in concert with （和...呼应，与...保持一致）the search results controller’s content. The search results controller, a UIViewController object specified by the searchResultsController property, manages the results of the search.
*  UISearchController定义了一个接口————管理搜索框的和搜索的结果保持一致。
*  搜索结果控制器searchResultsController管理搜索的结果  父类是UIViewController

#### Search Controller初始化
**Code**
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