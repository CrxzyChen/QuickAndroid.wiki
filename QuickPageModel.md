# QuickPageModel
public class QuickPageModel
This class will traversal all layout resource, find start in keyword that config in class Setting layout resource and build a page model tree.

#Autoload layout file name rule
**Example**
*keyword: main*
|name rule|description|
|-|-|
|main|1st level pagename|
|main_[string_1st]|2nd level pagename|
|main_[string_1st]_[string_2nd]|3rt level pagename|
## Property
|prototype|access modifier|type|description|
|------------|---------------------|------|---------------|
|HEADER_MODEL_NONE|public static final|int|sign of page don't use any header in this page|
|HEADER_MODEL_INHERIT|public static final|int|sign of page inherit parent header|
|mRoot|private|Page|page tree root note|
|mActivity|private|MainActivity|root point owner activity|
|mHeaderResourceList|private|List <string[]>| restore0 layout filename of header for load header|

## Method
|method|access modifiler|type|parameters|return|description|
|-|-|-|-|-|-|
|QuickPageModel|package-private|QuickPageModel|MainActivity activity|QuickPageModel instance|construct method of QuickPageModel, scan layout resource build page model tree|
|getRoot|package-private|QuickPageModel.Page|None|page model tree root point|return a page instance of page model tree root point|
## Inner Class
### Page
public class Page 
#### Property
|prototype|access modifier|type|default|description|
|------------|---------------------|------|---------|--------------|
|mResId|package-private|int|0|page model resource id|
|mPageLevel|package-private|int|0|layer level of page|
|currentChildIndex|public|int|0|current selected child index|
|mHeaderModel|package-private|int|HEADER_MODEL_INHERIT|current page's header model|
|mIsInitialize|package-private|boolean|false|sign of page whether be Initialize|
|mIsHeaderInitialize|package-private|boolean|false|sign of header whether be Initialize|
|mFileName|package-private|String|null|full filename of layout resource|
|mPageName|package-private|String|null|pagename|
|mAliasName|public|String|null|Alias name of page|
|mControllerClassName|package-private|String|null|guess page controller name|
|mControllerProtoClassName|package-private|String|null|restore prototype controller name of current page by page layer level|
|mView|package-private|View|null|page layout resource instance|
|mHeader|package-private|View|null|page header layout resource instance|
|mController|package-private|PageBase|null|current page controller instance|
|mParent|package-private|QuickPagaModel.Page|null|parent point of current page|
|mChildPages|package-private|Map <String, Page>|empty HashMap <String, Page> instance|the map of current page's child|
|mKeyToIndex|private| Map <String, Integer>|empty HashMap <String, Integer> instance|the map of key/pagename to index with current page| 
|mIndexToKey|private| Map <Integer, String>|empty SparseArray<Integer, String> instance|the map of  index to key/pagename with  current page| 

#### Method
|method|access modifiler|type|parameters|return|description|
|-|-|-|-|-|-|
|Page|package-private|Page|int pageLevel,String fileName,Page parent, int resId|Page instance|construct of Page,  build a instance use Page parameter, include install controller definded in Dictory of controller or system default group by pageLevel|
|getChildCount|public|int|None|child page count|provide a method of  get count of current page's child.
|getChild|public|Page|int index|Page child|return a Page instance of current Page by index if  exist|
|getChild| public|Page|String key|Page child|return a Page instance of current Page by key/pageName if exist|
|getView|public|View|None|View view|return a View instance of current|
|getKey|public|String|int index|String| translate index to key|
|getIndex|public|int|String key|int|translate key to index|
|addChild|package-private|void|String key, Page page|void|insert a new Page into current Page point|
|loadView|package-private|void|None|void|instantiate View of current Page and its all child, use MainActivity instance contentView as view if current page point is root|
|loadController|package-private|void|None|void|instanciate controller of current Page and its child's|
|loadPageMap|package-private|void|None|void|use controller mPageMap load translate map of key and index ,and page's aliasName|
|setKeyIndex|package-private|void|String key, int index|void|add translate Map of Key and Index with each other|
|loadHeader|package-private|void|None|void|load header of all page|
|getController|public|PageBase|None|PageBase controller of current page|return current controller of current page|
|setView|public|void|View view|void|set a View instance to current Page| 