> bundles assembler 致力于构建一个大型客户端工程的框架

bundles assembler具备如下能力：
- 🚀 App构建与启动速度：各个模块组件化，提高编译效率；业务模块插件化，提高启动时间与内存大小
- 📱 业务模块通讯IBC：自研IBC代码量少易使用

| 解耦的方式| 构建/执行  | 打包方式|
|------------ | ------------- | -------------|       
|组件化 |      编译时 |     aar/jar|
|插件化 |      运行时 |     apk/dex|

先定义一下bundle和foundation,bundle是依附于app framework的native bundle(静态组件，动态插件)、flutter bundle(被限制的动态插件)、react native bundle(动态插件)、hybrid bundle(动态插件)，有些bundle具有动态性能被app framework动态加载；foundation是赋予上层能力的基础服务，更像是一些用来快速开发页面的toolkits，比如网络、存储、图像、音视频都是foundation。bundle之间相互解耦，bundle之间的通信主要有两种页面路由和rpc。

![architecture](https://github.com/JamesfChen/bundles-assembler/blob/main/b/art/architecture.png)