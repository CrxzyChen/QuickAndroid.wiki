# MainActivity
## Prototype
|prototype|access modifier|type|description|
|------------|---------------------|------|---------------|
|mBackKeyPressed|private|boolean|record device's home key status of press, be used to jugde double click event.|
|mRootPage|public|ZeroPageBase|record root point of page tree.|
## Method
|method|access modifiler|type|parameters|description|
|-|-|-|-|-|
|onCreate|protected|void|Bundle savedInstanceState|override AppcompatActiviity bind activity layout，call onInitation method.|
|onInitiation|public|void|None|instantiate QuickPageModel and call onInitiation method of zero page.|
|onKeyDown|public|boolean|int keyCode, KeyEvent event|achieve home key double clicked exit the application|
