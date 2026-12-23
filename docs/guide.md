[← 返回产品首页](../README.md)　·　[English](../README.en.md)

# LumScena Vault 使用指南

适用版本为 **1.1.0 / UE 5.8.4 / Windows 64 位**。下面用一个休闲椅蓝图走一遍跨项目复用流程，所有路径和资产名称均为示例。

[安装](#install) · [连接库](#connect) · [入库](#send) · [查找](#find) · [导入项目](#import) · [离线交接](#exchange) · [常见问题](#faq)

<a id="install"></a>
## 01　安装并启用

适用于已经获得授权安装包的用户。公开仓库不包含安装包。

1. 关闭 UE，确认安装包与当前操作系统和引擎构建匹配。
2. 将解压出的 `LumScenaVault` 整个文件夹放进项目的 `Plugins` 目录。没有该目录时，在 `.uproject` 同级新建。
3. 核对路径为 `项目/Plugins/LumScenaVault/LumScenaVault.uplugin`。请勿嵌套两层同名文件夹。
4. 打开项目，在 **Edit → Plugins** 中搜索 **LumScena Vault**，启用并重启编辑器。
5. 进入 **Tools → LumScena Vault**。运行需要 **Python Editor Script Plugin** 和 **Editor Scripting Utilities**。

### 选择界面语言

打开 **Edit → Editor Preferences → Region & Language → Editor Language**，选择简体中文或英文。Vault 使用 UE 原生本地化资源，其他语言回退到英文。若界面没有立即刷新，关闭并重新打开面板，必要时重启 UE。此设置不会重命名共享库中的资产或分类。

<a id="connect"></a>
## 02　连接一个库

| 设置项 | 示例 | 作用 |
|---|---|---|
| Library Root | `Z:/StudioLibrary` | 磁盘或共享位置，指向包含 Content、Meta 和 library.db 的根目录 |
| Stable Path Prefix | `/Game` | UE 包路径的起点，决定哪些资产可以入库以及引用如何还原 |

**加入现有团队库**时，选择已经存在的根目录，按提示使用该文件夹。把路径前缀设置为与团队已有库一致。已有库的使用者可以在窗口右上角的 **Settings** 检查这两项。

**第一次试用**时，建议新建空目录并创建测试库。用一个小道具试完入库和导入流程，再切换团队库。确认共享目录的访问权限。请勿在资源管理器中直接移动库内文件。

> **为什么要保持前缀一致？** 如果蓝图保存在 `/Game/Furniture/BP_Lounge_Chair`，目标项目中的对应文件就在 `Content/Furniture/BP_Lounge_Chair.uasset`。修改分类不会移动它。已有资产入库后不要随意变更前缀。

<a id="send"></a>
## 03　把休闲椅送入库

1. 在 UE 内容浏览器中保存并选中 `BP_Lounge_Chair`，右键选择 **Send to LumScena Vault**。要作为主资产上传的普通蓝图需继承 Actor。
2. 在 **Upload Preview** 中核对主资产和自动收集的依赖。检查材质、贴图和网格体是否符合预期。
3. 对已有变更的条目选择处理方式。**Update** 归档当前库版本后写入新版本，**Ignore** 保留库版本。
4. 选好分类，确认后在库中查找资产。需要补充分类时，右键资产选择 **Add to Collection**。
5. 选中条目，在右侧标签栏录入 `walnut, boucle, rust`，按 Enter 保存。可用 Notes 补充尺寸或使用场景。

<a id="find"></a>
## 04　查找和预览

![按 oak 搜索演示库](../media/search.png)

- **Ctrl + K** 聚焦搜索框。可以按名称、路径、标签或备注查找。
- **Collections** 浏览人为整理的分类。**Folders** 查看原有目录。找不到条目时，先回到 **All Assets**，清空搜索词和标签过滤，再检查类型页签。
- 使用 **List** 核对长文件名，切回 **Grid** 查看缩略图。底部滑块可调节网格大小。
- **Favorite** 将常用条目加入收藏。收藏与最近查看记录按库保存在本机。
- 当前项目中已有对应资产时，双击条目或点击 **3D View（三维视图）** 只读预览本地副本。支持静态网格体、骨骼网格体、骨骼、材质、材质实例和 Actor 蓝图。只存在于共享库中的资产须先导入。按住 Alt 加鼠标左键旋转，中键平移，滚轮缩放。库缩略图和本地副本可能来自不同版本。

![列表模式查看资产名称及类型](../media/list.png)

<a id="import"></a>
## 05　导入另一个项目

在目标项目连接同一个库，选中休闲椅，展开 **Dependencies**。沿 **Depends On** 查看它依赖哪些资产，用 **Referenced By** 检查还有谁在用同一份依赖。

![展开依赖列表](../media/details.png)

点击 **Import to Project**，在 **Import Preview** 中逐项核对路径和版本。

> [!WARNING]
> **Overwrite** 会以库版本覆盖目标项目文件，插件不会替被覆盖的项目文件存档。先提交或备份本地修改。需要保留项目版本时选 **Ignore** 并检查引用是否兼容。

确认后，在内容浏览器按原包路径定位资产。打开蓝图检查网格和材质，确认外观与引用符合预期。

<a id="exchange"></a>
## 06　离线交接

| 操作 | 数据流向 |
|---|---|
| Send to LumScena Vault | 当前项目 → 库 |
| Export as Package | 库 → `.lumvault` 文件 |
| Import Package | `.lumvault` 文件 → 另一个库 |
| Import to Project | 库 → 当前项目 |

发送方在库中右键选择 **Export as Package**。接收方打开目标库，从右上角菜单选择 **Import Package**，核对差异后确认。如需在项目中使用，再选择 **Import to Project**。

<a id="faq"></a>
## 常见问题

**启动时提示需要重新编译？**<br>
检查插件路径、安装包版本和引擎构建是否匹配。源码版引擎、不同平台或不同编辑器配置可能需要单独的二进制版本。

**同事看不到刚上传的资产？**<br>
先确认两台电脑打开的是同一共享目录，前缀一致且有读取权限。点击刷新，清空筛选条件。共享盘掉线时先恢复连接，避免误建新库。

**角色动画导入后无法直接播放？**<br>
确认动画与角色使用兼容的骨骼，并检查目标项目所需的插件。资产转移不会自动完成动画重定向。

**需要反馈问题？**<br>
[提交问题](https://github.com/PizzaHunters/LumScenaVault-Showcase/issues/new)，提供 UE 版本、插件版本、操作步骤和预期结果。请先遮挡用户名、内部路径及未公开素材，勿上传工程或安装包。
