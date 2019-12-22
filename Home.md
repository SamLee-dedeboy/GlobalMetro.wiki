Welcome to the GlobalMetro wiki!

### app概述
GlobalMetro是一款基于ios的app，旨在为用户提供全世界的地铁线路图。由于GlobalMetro的背后团队只有一个人，所以不可能由我来为用户提供全世界的线路图内容。因此，GlobalMetro的线路图内容全部由用户自己编辑，上传。用户可以在坐地铁时，拿出手机，使用GlobalMetro编辑他所坐地铁的线路图。

### 使用说明：
打开app后默认进入主页面，在搜索（Search）页面可以搜索GlobalMetro服务器上保存的线路图，在本地（Local）页面可以看到本地保存的线路图。
点击Empty项可以新建一个空白线路图。如下所示：

![](https://github.com/SamLee-dedeboy/GlobalMetro/blob/master/wikiImage/%E6%90%9C%E7%B4%A2%E9%A1%B5%E9%9D%A2.png)

![](https://github.com/SamLee-dedeboy/GlobalMetro/blob/master/wikiImage/EmptyMap.png)

由于该地图没有任何线路，站点，所以是完全空白的。点击左上方的Edit按钮进入编辑模式，会弹出五个按钮，分别为：添加线路，添加站点，删除站点，保存到本地，上传到服务器。如下所示：

![](https://github.com/SamLee-dedeboy/GlobalMetro/blob/master/wikiImage/EditMode.png)

由于该地图没有任何线路，所以不能添加站点，因此站点按钮是失效的。点击添加线路的按钮，会弹出添加线路页面，如下：

![](https://github.com/SamLee-dedeboy/GlobalMetro/blob/master/wikiImage/CreateLinePage.png)

在该页面中输入线路名，选择线路的代表颜色。页面中会提供示意图来让用户判断颜色是否正确。点击保存后，添加站点按钮就会生效。

点击添加站点按钮，弹出如下的页面：

![](https://github.com/SamLee-dedeboy/GlobalMetro/blob/master/wikiImage/createNodePage.png)

在该页面中可以输入站点名，所属线路，以及其他描述信息。添加站点后，地图上就会自动绘制出相应的站点。站点的名称（Label）和站点本身都是可拖动的，这样用户就可以仿照现实中的线路图进行编辑。如下所示：

![](https://github.com/SamLee-dedeboy/GlobalMetro/blob/master/wikiImage/addNodeDemo.png)

注意地图是可拖动，放缩的。默认将站点添加到地图的中心，而默认的显示窗口在地图的左上角，因此需要拖动或缩小地图后才能看到第一个添加的站点。

所属线路可以是属于多条线路的，这种情况下该站点是转乘站，地图中会以黑色的边缘示意转乘站。如下所示：

![](https://github.com/SamLee-dedeboy/GlobalMetro/blob/master/wikiImage/CrossNodeDemo.png)

点击删除按钮，会自动将选中的站点删除，并重新连接同一线路下相邻的站点。比如，将上图中的PKU删除，则NJU和QHU会自动连接到一起。

![](https://github.com/SamLee-dedeboy/GlobalMetro/blob/master/wikiImage/DeleteNodeDemo.png)

在浏览模式下，点击一个站点可以浏览该站点的详细信息。在编辑模式下点击则可以修改这个站点。

点击保存，输入文件名后，可以将线路图保存到本地。点击上传则会将该地图上传到服务器。（现实中可能需要考虑地图的有效性，比如管理员审核，但这里就不考虑了）

退出，切换到Local页面，可以看到本地保存的地图。然后同样可以浏览，编辑这些地图。

一些小Bug：






