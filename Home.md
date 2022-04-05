## bundles assembler

先定义一下bundle和foundation,bundle是依附于app framework的native bundle(由多个静态组件组成，动态插件)、flutter bundle(被限制的动态插件)、react native bundle(动态插件)、hybrid bundle(动态插件)，有些bundle具有动态性能被app framework动态加载；foundation是赋予上层能力的基础服务，更像是一些用来快速开发页面的toolkits，比如网络、存储、图像、音视频都是foundation。bundle之间相互解耦，bundle之间的通信主要有两种页面路由和rpc。

![architecture](https://github.com/JamesfChen/bundles-assembler/blob/main/b/art/architecture.png)