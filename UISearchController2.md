原文地址：http://www.appcoda.com/custom-search-bar-tutorial/


#### Loading and Displaying Sample Data

We are going to get started by loading the contents of the countries.txt file into an array so we have a datasource for our tableview. Also, we’ll display the entire list of countries in it. Once we do so, we can totally focus on the search functionality we’ll implement in two different ways.

首先我们把 countries.txt 文件的内容加载到一个数组中，作为TableView的DataSource。而且我们是一次性加载全部的国家，这样做的话，我们可以完全把主要精力放在实现搜索功能的两种途径上。

Our initial move right before we load the contents of the file into an array, is to declare a few properties in the ViewController class. Then, we’ll be able to work using them directly. At the top of the class in the ViewController.swift file add the next three lines:
在加载文本之前，我们先声明几个ViewController的属性，这样我们就可以直接使用他们了。

> var dataArray = [String]()
> var filteredArray = [String]()
> var shouldShowSearchResults = false

Let me explain a bit now. The dataArray array will contain the contents of the file, meaning the list of the countries that will be displayed in the tableview. Note that this array will be used as a datasource only when no searching is being performed. In case the user has started searching, then the filteredArray array will be used as the datasource, as it will contain only the countries matching to the search term. The actual array that should be used as a datasource for the tableview will be specified by the value of the shouldShowSearchResults property. When it’s true, then the contents of the filteredArray will be used; when it’s false, the dataArray array will be used instead.
这里我先稍微说明一下。dataArray这个数组用来装文本内容，意味着这些国家将会在列表上展示。这个数组只在搜索框没有执行时的数据源。filteredArray 作为搜索状态下的数据源。执行时是通过shouldShowSearchResults属性来指定其为tableview的数据源。UISearchController有一个active属性，如果属性为true,使用filteredArray；如果为false，则使用dataArray

Now, let’s load the data from the countries.txt file into the dataArray, so we can use it with our tableview. In the starter project there is an initial implementation of the tableview, but we’re going to enrich it as we proceed. We’ll start coding a new custom function named loadListOfCountries(). Here’s what we’ll do here: At first we’ll load all the file contents into a string, and then we’ll “break” that string into an array based on the new line (enter) character. The resulting array will be the original datasource for the tableview. Let’ see it:

现在让我们加载 countries.txt 文件里的数据到数组，这样在tableview中就可以直接用了。在我们的起始项目文件中，有一个tableview的初始化，接下来我们将在这里丰富点东西。首先先添加一个loadListOfCountries()方法。这个方法里我们将做这些事情：首先我们把文件所有的内容加载到一个String，接着我们对String进行文本分词，每个词占一行，每个词作为一项存入到数组中。生成的数组将作为tableview的原始数据。

func loadListOfCountries() {
    // Specify the path to the countries list file.
    let pathToFile = NSBundle.mainBundle().pathForResource("countries", ofType: "txt")
    if let path = pathToFile {
        // Load the file contents as a string.
        let countriesString = String(contentsOfFile: path, encoding: NSUTF8StringEncoding, error: nil)!
 
        // Append the countries from the string to the dataArray array by breaking them using the line change character.
        dataArray = countriesString.componentsSeparatedByString("\n")
        // Reload the tableview.
        tblSearchResults.reloadData()
    }
}

loadListOfCountries()要被调用,当然是在viewDidload()中进行最为合适的啦。


###Configuring the UISearchController
In order to use the UISearchController and perform search in the tableview data, it’s necessary to declare such a property first. So, in the top of the ViewController class just add the following line:
为了使用 UISearchController 来搜索tableview中的数据，有必要我们先声明一个UISearchController对象

var searchController: UISearchController!

For our purpose we will implement a new custom function that we’ll name configureSearchController(). In it, we’ll initialize the property we declared right above, and then we’ll set a few properties of it. Actually, the search controller is a view controller having some additional special properties.

configureSearchController（）声明一个方法来达到我们的目的。这里，我们声明了下面的这些属性。实际上，搜索控制器就是一个有一些特殊属性的视图控制器。

One of those properties is the searchBar which represents programmatically the search bar view that appears at the top of the tableview. Some of the properties we’ll set in the next method regard it as well. The search bar view doesn’t automatically appear to the tableview; we have to do that manually as you’ll see next. There are many things one can configure in both the search controller and the search bar so the default controls can be parameterized as much as possible. Detailed information you’ll find here and here.
其中的一个属性出现在tableview顶部的searchBar，通过代码创建。

Let’s get started with the new function where we’ll see almost one by one all the configuration we’ll do. At first, let’s initialize the searchController:
上面提到的这些属性我们会在接下来的方法中陆续实现。接下来让我们初始化searchController

func configureSearchController() {
    searchController = UISearchController(searchResultsController: nil)
}


Here’s an important detail: In our demo application the tableview that displays the search results exists in the same view controller that the search controller exists. However there are cases where the view controller displaying the search results is other than the one the search is being performed, and the search controller has to know that somehow. The only way is through the above initializer. When the nil value is passed as an argument, the search controller knows that the view controller that exists to is also going to handle and display the search results. In any other case the results view controller is a different one.

这里有一个很重要的细节：在我们的demo中，搜索结果和初始数据是展示在同一张列表中。这里可以通过上面的初始化函数进行配置。nil的话，就是同一张列表展示，如果不是，则是在另一张列表张进行展示。

There are two ways that we can use in order to be able to update the tableview with the search results as we type the search term. The first one is to use a delegate method of the search bar, and the second one is to make the ViewController class the delegate of the searchResultsUpdater property of the search controller.
这里有两种更新搜索结果的方法：一个是使用searchbar的代理；一个使用searchController 的 searchResultsUpdater 属性。

We’ll see how the first approach is used later when we’ll write our own custom search controller, so let’s stick to the second way for now. By doing so, we have to make the ViewController conform to a specific protocol, named UISearchResultsUpdating. This protocol has been first-presented in iOS 8, and it does what I described exactly: It updates the search results based on the search term we’re typing. There’s just one delegate method we’ll have to implement, but we’ll do so later. For now, let’s include it in the protocols that our class already conforms to:

第一种途径我们在自定义搜索框中再演示，所以我们直接使用第二种方式。如果这么做，首先我们得让控制器遵守UISearchResultsUpdating 协议。这个协议在ios8中首次展示，就像我描述的那样，这个协议能根据我们的输入更新我们的搜索结果。这里就这有这一个代理我们需要声明，但这个我们待会儿演示。这里，先让我先把它引进来。

class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource, UISearchResultsUpdating

Back to our new function again, let’s get going by adding the next line that will add one more piece to the puzzle:

func configureSearchController() {
    ...
 
    searchController.searchResultsUpdater = self
}

回到configureSearchController（）这个方法，

Further than than, you can add any other properties depending on your needs. For example, the following one dims view while we’re still typing the search term if it gets the true value:
扩展一下，你可以根据你的需要添加其它属性。比如，下面这个属性，当你搜到正确的结果时，隐藏view.

func configureSearchController() {
    ...
 
    searchController.dimsBackgroundDuringPresentation = true
}


Usually there’s no reason to dim the view when the search controller exists in the same view controller with the results tableview. So, set the false value to the above property.

Let’s deal a bit with the search bar now, and let’s specify a placeholder text that will appear on it:
设置搜索框的占位字符
func configureSearchController() {
    ...
 
    searchController.searchBar.placeholder = "Search here..."
}

Also, let’s make our class the delegate of the search bar so we can use some delegate methods of it later on:
声明searchBar的delegate，这样后面就可以调用它的代理方法
func configureSearchController() {
    ...
 
    searchController.searchBar.delegate = self
}

And here’s a small trick needed to make the search bar get its proper size and be displayed in the tableview:
这里有一个小技巧，让搜索框适应tableview的布局
func configureSearchController() {
    ...
 
    searchController.searchBar.sizeToFit()
}

Displaying the search bar in the tableview requires the following line:
把搜索框展示在tableview的headerView中
func configureSearchController() {
    ...
 
    tblSearchResults.tableHeaderView = searchController.searchBar
}

Here’s the whole method in one place:
这里定义了所有的属性
func configureSearchController() {
    // Initialize and perform a minimum configuration to the search controller.
    searchController = UISearchController(searchResultsController: nil)
    searchController.searchResultsUpdater = self
    searchController.dimsBackgroundDuringPresentation = false
    searchController.searchBar.placeholder = "Search here..."
    searchController.searchBar.delegate = self
    searchController.searchBar.sizeToFit()
 
    // Place the search bar view to the tableview headerview.
    tblSearchResults.tableHeaderView = searchController.searchBar
}

Now go to the top of the class and adopt the UISearchBarDelegate protocol as well:
在顶部类声明的地方添加UISearchBarDelegate协议
class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource, UISearchResultsUpdating, UISearchBarDelegate
Lastly, in the viewDidLoad() function let’s call the above one:

override func viewDidLoad() {
    ...
 
    configureSearchController()
}

The above is what you need so you can display a search bar in a tableview using the brand标签 new UISearchController. Now, we can proceed and handle the search results. For now, don’t mind about the errors Xcode is showing, they’ll be gone once we write the missing delegate functions.
这样搜索框就出现在你的tableView中了。现在我们开始处理搜索的结果，请忽略这里的错误提示，后面我们补上它的代理方法就行了。


All the above are great, but still there’s a big piece missing here. Up until now we haven’t dealt with the filteredArray array at all, so the above delegate methods are not going to have the desired effect. In the previous part we adopted the UISearchResultsUpdating protocol, and there I had said that there’s just one delegate method that we have to implement. Well, in that method that you can see right next, we filter the original data based on the typed search term, and the matching results are stored in the filteredArray array. Here it is:
上面的看起来很不错，但还是缺失了一块。知道现在我们都没有处理filteredArray，所以上面的也没有达到我们想要的效果。

func updateSearchResultsForSearchController(searchController: UISearchController) {
    let searchString = searchController.searchBar.text
 
    // Filter the data array and get only those countries that match the search text.
    filteredArray = dataArray.filter({ (country) -> Bool in
        let countryText: NSString = country
 
        return (countryText.rangeOfString(searchString, options: NSStringCompareOptions.CaseInsensitiveSearch).location) != NSNotFound
    })
 
    // Reload the tableview.
    tblSearchResults.reloadData()
}

Let’s take a deeper look at what is going on here. At first, we access and store the typed search term in a local constant named searchString. We could have avoided doing this, but it makes our work more convenient.
让我们深入研究一下。首先，

#### Summary
Taking a quick look at what we’ve done in all the previous parts of this tutorial, it’s easy to understand that working either with the UISearchController that iOS 8 provides, or by customizing the search bar and the search controller, the result is always the same: You can add search functionality in your apps pretty fast. If your application doesn’t demand UI modification then you can stick to the default appearance of the search bar. If you need though to apply some custom touches, then you can do that too, as now you know the way. Hopefully this tutorial will be your guide in your future implementations, and with that I think it’s time to leave you. Happy searching!

快速回顾一下这篇教程里几个重要的地方：很容易理解，无论是通过iOS8 UISearchController , 还是自定义的searchBar和searchController 结果都是一样的。







