### 技术比较

|组件通信库|构建耗时|aaa
|---|---|---|
|Andromeda| |  |
|ARouter|  |   |
|WMRouter|  |  |
|IBC| |

|框架| 组件挑选| b
|---|---|---|
|DDComponentForAndroid| | |
|ModularizationArchitecture| |
|bundles-assembler|


> bundles assembler 是一款编排bundle以此获取 构建速度/启动速度/内存占用/包体积 最大收益的项目

先定义一下bundle和foundation,bundle是依附于app framework的native bundle(静态组件，动态插件)、flutter bundle(被限制的动态插件)、react native bundle(动态插件)、hybrid bundle(动态插件)，有些bundle具有动态性能被app framework动态加载；foundation是赋予上层能力的基础服务，更像是一些用来快速开发页面的toolkits，比如网络、存储、图像、音视频都是foundation。bundle之间相互解耦，bundle之间的通信主要有两种页面路由和rpc。

![architecture](https://github.com/JamesfChen/bundles-assembler/blob/main/b/art/architecture.png)

### 能力
声明了一些名词解释，我们来看看bundles assembler能提供怎么样的能力：
- 🚀 App构建与启动速度：构建期将模块组件化，提高构建效率；运行期将业务模块插件化，提高启动时间与内存占用大小
- 📱 业务模块通讯IBC：自研IBC代码量少易使用

### 实现原理
对于bundle的加载方式有如下三种：
- bundle立即加载(instant load)
- bundle延迟加载(delay load)
- bundle懒加载(lazy load)

先来说说立即加载，通过dexbuilder在编译期间将aar/jar的dex整合到app的dex中，然后经过art加载执行。
再来说说延迟加载 与 懒加载 ，两者的区别在于，前者会在MQ处于idle或者 draw end的阶段进行加载，不与界面的初始绘制抢夺cpu，后者使用时才会进行加载。两者的共同点都是利用了插件化的技术实现，经由apkbuilder打包为apk，在安装加载时，会被extra出dex被ClassLoader加载 或者 直接被LoaderApk加载。

| 解耦的方式| 构建/执行  | 打包方式|
|------------ | ------------- | -------------|       
|组件化 |      编译时 |     aar/jar|
|插件化 |      运行时 |     apk/dex|