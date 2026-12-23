<p align="center"><img src="media/cover.svg" width="100%" alt="LumScena Vault · 光合造境 · Unreal Engine 共享资产库"></p>

<p align="center"><b>简体中文</b>　/　<a href="README.en.md">English</a>　　 <a href="docs/guide.md">操作指南</a>　·　<a href="docs/guide.md#faq">常见问题</a>　·　<a href="https://github.com/PizzaHunters/LumScenaVault-Showcase/issues">反馈问题</a></p>

# LumScena Vault · 虚幻引擎共享资产库

在 Unreal Editor 里搜索团队的模型、蓝图、材质和动画，选中需要的资产，检查依赖，再导入当前项目。

例如，场景美术想复用另一个项目里的休闲椅。打开 Vault，找到椅子蓝图，就可以沿着依赖列表查看它使用的网格和材质。导入前还能检查当前项目有没有同路径的资产。

**UE 5.8.4 · Win64 · 简体中文 / English · HDRI 只读预览**

## 91 秒演示 · 从入库到跨项目复用

[![观看 LumScena Vault 横版演示](media/video/LumScena-Vault-Cover.png)](https://raw.githubusercontent.com/PizzaHunters/LumScenaVault-Showcase/main/media/video/LumScena-Vault-16x9.mp4)

**[下载横版视频（MP4）](https://raw.githubusercontent.com/PizzaHunters/LumScenaVault-Showcase/main/media/video/LumScena-Vault-16x9.mp4)**　·　中文配音与字幕　·　01:31

## 资产库界面

![UE 资产库界面，左侧分类、中间缩略图和右侧资产详情](media/library.png)

> **演示环境**　LumScena Vault 1.1.0 · Unreal Engine 5.8.4 · Windows 64 位<br>
> 家具示例使用自制缩略图，材质流程使用编辑器实拍截图。此仓库仅展示产品和文档，不提供源码、插件安装包或示例资产下载。

## 跟随 UE 编辑器语言

LumScena Vault 使用 UE 原生本地化。团队成员可以用不同语言浏览同一个库。插件提供**简体中文和英文**，其他编辑器语言回退到英文。部分底层诊断信息仍为英文。

在 **编辑 → 编辑器偏好设置 → 区域和语言 → 编辑器语言** 中切换。若当前面板仍显示旧文案，重新打开面板，必要时重启编辑器。

| 英文界面 | 简体中文界面 | 用途 |
|---|---|---|
| Send to Library | 发送到资产库 | 上传所选资产 |
| Characters → Male / Female / Child | 角色 → 男性 / 女性 / 儿童 | 按角色分类浏览 |
| Dependencies | 依赖项 | 查看关联资产 |
| Import to Project | 导入项目 | 将所选内容复制到当前项目 |

切换语言只改变界面及内置分类的显示。资产名称、包路径、用户标签和备注保持原样。

## 图解 · 一份材质和四张贴图

以下截图来自 UE 英文界面。点开图片可查看大图。库路径为示例，请使用团队实际配置。

### 连接并浏览

在 **工具** 菜单打开插件，选择包含 `Content`、`Meta` 和 `library.db` 的根目录。分类按用途整理资产，文件夹保留原目录结构。

| 01 · 打开插件并连接资产库 | 02 · 浏览资产库 |
|:---:|:---:|
| [![打开插件并连接资产库](media/walkthrough/01.png)](media/walkthrough/01.png) | [![浏览资产库](media/walkthrough/02.png)](media/walkthrough/02.png) |

### 上传并核对

在内容浏览器右键选择 **发送到 LumScena Vault**。示例中只选中了 `M_PBR`，上传预览列出了另外四张贴图。确认依赖后，选择分类并添加标签。

| 03 · 核对上传清单 | 04 · 查看材质详情 |
|:---:|:---:|
| [![核对上传清单](media/walkthrough/03.png)](media/walkthrough/03.png) | [![查看材质详情](media/walkthrough/04.png)](media/walkthrough/04.png) |

### 只读预览与跨项目导入

源项目已有本地副本时，双击条目即可在 UE 原生 HDRI 场景中查看。支持静态网格体、骨骼网格体、骨骼、材质、材质实例和 Actor 蓝图。按住 **Alt + 左键** 旋转，中键平移，滚轮缩放。

在目标项目里展开 **依赖项**，选择 **导入项目** 并核对路径。仅在共享库中的资产需要先导入才能三维预览。覆盖前请备份本地修改。

| 05 · 只读 HDRI 预览 | 06 · 检查依赖并导入 |
|:---:|:---:|
| [![只读 HDRI 预览](media/walkthrough/05.png)](media/walkthrough/05.png) | [![检查依赖并导入](media/walkthrough/06.png)](media/walkthrough/06.png) |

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
