### 使用到的框架（Frameworks）：
UIKit，SpriteKit。颜色选择器是第三方库EFColorPicker，用cocoapods导入。

### 数据结构（Model）：
1. 地图：MetroMap, 主要包含一个MetroLine类型的数组，还实现了添加、删除线路、节点等功能。
2. 线路：MetroLine, 主要包含一个MetroNode类型的数组。
3. 站点：MetroNode, 继承自SKShapeNode, 除了包含站点的基本信息外，还包含了站点的绘制方式，包括：Label坐标，站点坐标，颜色等。

### 核心MVC：
1. MapViewController: 即显示地图的Controller。MapViewController的Model即是MetroMap，View则是MetroMapView
2. MetroMapView：继承自SKView，用于绘制地图和响应用户事件。MetroMapView还嵌套在一个ScrollView中，实现了拖动，放缩的功能。

其他MVC就不再赘述。

### UI：
所有的UI都使用了Auto Layout，在不同机型上都可以适配。

但有些UI还是不能够清晰地表达该组件的交互性。比如创建站点时，选择站点的线路的UI，线路按钮最好能够有边框，提示用户这是个可交互的UI。

### 后台：
1. Node.js，服务器代码在server.js中，用于响应用户请求，主要是上传和下载地图文件。服务器地图保存在server/MetroMap中。
2. 地图文件使用JSON格式，所有Model都实现了Codable。



