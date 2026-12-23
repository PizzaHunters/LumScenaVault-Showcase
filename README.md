<p align="center"><img src="media/cover.svg" width="100%" alt="LumScena Vault · 光合造境 · Unreal Engine 共享资产库"></p>

<p align="center"><b>简体中文</b>　/　<a href="README.en.md">English</a>　　 <a href="docs/guide.md">操作指南</a>　·　<a href="docs/guide.md#faq">常见问题</a>　·　<a href="https://github.com/PizzaHunters/LumScenaVault-Showcase/issues">反馈问题</a></p>

# LumScena Vault · 虚幻引擎共享资产库

在 Unreal Editor 里搜索团队的模型、蓝图、材质和动画，选中需要的资产，检查依赖，再导入当前项目。

例如，场景美术想复用另一个项目里的休闲椅。打开 Vault，找到椅子蓝图，就可以沿着依赖列表查看它使用的网格和材质。导入前还能检查当前项目有没有同路径的资产。

## 91 秒演示 · 从入库到跨项目复用

[![观看 LumScena Vault 横版演示](media/video/LumScena-Vault-Cover.png)](https://raw.githubusercontent.com/PizzaHunters/LumScenaVault-Showcase/main/media/video/LumScena-Vault-16x9.mp4)

**[下载横版视频（MP4）](https://raw.githubusercontent.com/PizzaHunters/LumScenaVault-Showcase/main/media/video/LumScena-Vault-16x9.mp4)**　·　中文配音与字幕　·　01:31

## 资产库界面

![UE 资产库界面，左侧分类、中间缩略图和右侧资产详情](media/library.png)

> **演示环境**　LumScena Vault 1.1.0 · Unreal Engine 5.8.4 · Windows 64 位<br>
> 截图来自独立的 UE 演示工程，使用自制家具缩略图和示例数据。此仓库仅展示产品和文档，不提供源码、插件安装包或示例资产下载。

## 第一次使用

| | 在编辑器里做什么 | 你会得到什么 |
|---|---|---|
| **01　连接** | 打开 **Tools → LumScena Vault**，设置 Library Root | 查看自己或团队维护的资产库 |
| **02　入库** | 在内容浏览器选中资产，右键 **Send to LumScena Vault** | 核对主资产、依赖项和入库位置 |
| **03　查找** | 按 **Ctrl + K**，输入名称、路径、标签或备注 | 使用分类和类型页签进一步缩小范围 |
| **04　复用** | 选中资产，展开 **Dependencies**，点击 **Import to Project** | 核对同路径文件后，把所选资产及所需依赖导入项目 |

[查看详细安装与操作步骤 →](docs/guide.md)

## 在库里找一件家具

### 用同一个词找模型和材质

输入 `oak`，可以同时找到橡木家具和木材质。左侧的 **Collections** 按用途归类，**Folders** 则按原有目录浏览。同一件资产可以加入多个集合，无需挪动源文件。

### 只看材质

切换到 **Materials**，查看材质球的颜色与表面细节。需要对照命名时，可以[切换到列表视图](media/list.png)。经常要用的资产可以加入 **Favorites**，**Recent** 则能找回最近查看过的条目。

| [按关键词搜索 ↗](media/search.png) | [按资产类型筛选 ↗](media/materials.png) |
|:---:|:---:|
| [![搜索 oak 的结果](media/search.png)](media/search.png) | [![材质页签](media/materials.png)](media/materials.png) |

### 先检查引用，再决定是否导入

右侧详情会显示包路径、源项目、引擎版本和依赖。**Depends On** 列出它用到的资产，**Referenced By** 列出库中引用它的资产。发现同路径不同内容时，先确认应该保留哪个版本。

| [列表视图 ↗](media/list.png) | [依赖与引用 ↗](media/details.png) |
|:---:|:---:|
| [![按行查看名称和类型](media/list.png)](media/list.png) | [![展开依赖列表](media/details.png)](media/details.png) |

## 支持的主要资产

| 类型 | 示例 |
|---|---|
| 场景与道具 | 静态网格体、基于 Actor 的蓝图 |
| 材质与贴图 | 材质、材质实例、二维纹理、立方体纹理 |
| 角色 | 骨骼网格体、骨骼、物理资产 |
| 动画 | 动画序列、蒙太奇、动画蓝图、混合空间、姿势资产 |
| 程序化内容 | PCG 图与图实例，目标项目需启用相应插件 |

**离线交接**　使用 `.lumvault` 把选定资产和依赖交给另一个库。接收方可以先对比差异，再决定是否导入。[查看交接流程](docs/guide.md#exchange)

---

**光合造境 · LumScena**　｜　[使用指南](docs/guide.md)  ·  [English](README.en.md)  ·  [问题反馈](https://github.com/PizzaHunters/LumScenaVault-Showcase/issues)
