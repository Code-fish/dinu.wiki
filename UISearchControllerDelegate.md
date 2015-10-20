This protocol defines delegate methods for UISearchController objects.
这份协议定义了UISearchController 的代理方法

####Presenting and Dismissing the Search Controller
#####didDismissSearchController:  SearchController消失时调用
Called when the search controller **has been** automatically dismissed.

`optional func didDismissSearchController(_ searchController: UISearchController)`

This method is only called when the search controller is automatically dismissed. It is not called if you explicitly dismiss the search controller.

#####didPresentSearchController:
Called when the search controller has been automatically presented.

`optional func didPresentSearchController(_ searchController: UISearchController)`

This method is only called when the search controller is automatically presented. It is not called if you explicitly present the search controller.

#####presentSearchController:
Presents the designated search controller. 展示指定的搜索结果

`optional func presentSearchController(_ searchController: UISearchController)`
参数是UISearchController类型的

This method is called when the user begins editing in the search controller or the active property is set to YES. A default presentation is performed if you do not implement this method or present the controller yourself.


#####willDismissSearchController:
Called when the search controller **is to be **automatically dismissed.

`optional func willDismissSearchController(_ searchController: UISearchController)`

This method is only called when the search controller is automatically dismissed. It is not called if you explicitly dismiss the search controller.


#####willPresentSearchController:
Called when the search controller is to be automatically displayed.

`optional func willPresentSearchController(_ searchController: UISearchController)`

This method is only called when the search controller is automatically presented. It is not called if you explicitly present the search controller.


