### 使用到的框架（Frameworks）：
UIKit，SpriteKit。颜色选择器是第三方库EFColorPicker，用cocoapods导入。

### 数据结构（Model）：
1. 地图：MetroMap, 主要包含一个MetroLine类型的数组，还实现了添加、删除线路、节点等功能。
2. 线路：MetroLine, 主要包含一个MetroNode类型的数组。
3. 站点：MetroNode, 继承自SKShapeNode, 除了包含站点的基本信息外，还包含了站点的绘制方式，包括：Label坐标，站点坐标，颜色等。

### 核心MVC：
1. MapViewController: 即显示地图的Controller。一方面，MapViewController的Model即是MetroMap，View则是MetroMapView
2. MetroMapView：继承自SKView，用于绘制地图和响应用户事件。MetroMapView还嵌套在一个ScrollView中，实现了拖动，放缩的功能。

其他MVC就不再赘述。

### UI：
所有的UI都使用了Auto Layout，在不同机型上都可以适配。

但有些UI还是不能够清晰地表达该组件的交互性。比如创建站点时，选择站点的线路的UI，线路按钮最好能够有边框，提示用户这是个可交互的UI。

### 后台：
1. Node.js，服务器代码在server.js中，用于响应用户请求，主要是上传和下载地图文件。服务器地图保存在server/MetroMap中。
2. 地图文件使用JSON格式，所有Model都实现了Codable。


### 一些有待修复的小Bug：
1. 如果输入重复的站点名，会导致程序崩溃。（保存站点前需要进行检查）
2. 如果Server发送的文件解析出现问题，会导致程序崩溃。（若解析失败，应弹出提示框）
3. 保存到本地的地图，在某些情况下需要重启App才能在Local页面中看到。（暂时不清楚原因）
4. 在CreateNode页面中，如果可选的线路只有一条，则会显示在CollectionView的中心，而不是左上角。但如果有两个以上则会正常显示。
5. ScrollView的默认显示窗口在左上角，导致新添加的站点需要拖动或缩放后才能看到（影响用户体验）
6. 代码的可读性比较差，缺少注释，有很多冗余代码需要清理。
7. 上述Bug由于时间原因没有修复，该Bug是最严重的Bug

