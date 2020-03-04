# PageBase 
abstract public class PageBase
## Property
|prototype|access modifier|type|description|
|------------|---------------------|------|---------------|
|mApp|public|MainApplication|MainApplication instance|
|mActivity|public|MainActivity|MainActivity instance|
|mView|protected|View|current page view instance|
|mPageMedel|public|QuickPageModel.Page|current page model instance|
|mPageMap|pageage-private|Map<string,string[]>|restore simple information of current page|


## Method
|method|access modifiler|type|parameters|return|description|
|-|-|-|-|-|-|
|PageBase|package-private|Pagebase|MainActivity activity, QuickPageModel.Page pageModel|None|initial variable and called by QuickPageModel commonly|
|setPageMap|public|void|Map <String, String[]> pageMap|None|set Page simple info like entrance string or icon|
|show|public|void|None|None|recurrent call all child onShow，used to process onShow event|
|onHeaderInitialInitalize|public|void|View header|None|current layer header Initalize method|
|onHeaderShow|public|void|View header|None|when header be showed call this method|
|selectPage|public|void|int index|None|be used to shift the child page under current page,  call onIntiation method when selected page is uninitialize and call show method when second and more be selected. |
|showHeader|private|void|None|None|show header by call getHeader to find it, call onHeaderInitialize method of header owner when header first time be showed and call onHeaderShow if header second and more times be showed|
|getHeader|public|QuickPageModel.Page|None|return a page controller instance of header owner |call this method to search which header should be show，if current set header layout use current header，if not， call getHeader method of children pages to find header, if also has no find，try to find parent header and common header. |
|onInitiation|abstract public|void|None|None|call this method to process Initiation task|
|onShow|abstract public|void|None|None|call this method to process task when page second and more be showed|
## Inner Class
### PageHandler 
public static abstract class PageHandler extends Handler
#### Property
|prototype|access modifier|type|description|
|------------|---------------------|------|---------------|
|mOuterClass|protected|WeakReference <PageBase>|a weak reference of current page instance|
#### Method
|method|access modifiler|type|parameters|return|description|
|-|-|-|-|-|-|
|PageHandler|PageBase page|PageHandler|PageBase page|PageHandler instance|the construct method for PageHandler, initialize variable mOuterClass|
|handleMessage|abstract public void|void|Message msg|None|override the handleMessage of Handler, limit a class Handler prototype|