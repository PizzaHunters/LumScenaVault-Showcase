![LumScena Vault — a shared asset library for Unreal Engine](media/cover.svg)

[简体中文](README.md)　/　**English**　 · 　[操作指南](docs/guide.md)　 · 　[Report an issue](https://github.com/PizzaHunters/LumScenaVault-Showcase/issues)

# LumScena Vault

Find a prop from another Unreal project, inspect its materials and dependencies, and bring it into your current project without leaving the editor.

**UE 5.8.4 · Win64 · English / 简体中文 · Read-only HDRI preview**

## A 91-second product tour

[![Watch the LumScena Vault landscape tour](media/video/LumScena-Vault-Cover.png)](https://raw.githubusercontent.com/PizzaHunters/LumScenaVault-Showcase/main/media/video/LumScena-Vault-16x9.mp4)

**[Download the video (MP4)](https://raw.githubusercontent.com/PizzaHunters/LumScenaVault-Showcase/main/media/video/LumScena-Vault-16x9.mp4)** · Mandarin narration and Chinese captions · 01:31

## Library view

![Library overview with collections, asset tiles and the details inspector](media/library.png)

**Tested environment** — Unreal Engine 5.8.4, Windows x64, LumScena Vault 1.1.0. Screenshots show the editor running with illustrative catalog entries and original sample renders.

## Editor language

Vault uses Unreal Engine’s native localization system. Each teammate can browse the same library in **English or Simplified Chinese**. Other editor languages fall back to English. Some technical diagnostics remain in English.

Choose **Edit → Editor Preferences → Region & Language → Editor Language**. Reopen the panel or restart the editor if a label still shows the previous language.

| English | Simplified Chinese | Purpose |
|---|---|---|
| Send to Library | 发送到资产库 | Publish the selection |
| Characters → Male / Female / Child | 角色 → 男性 / 女性 / 儿童 | Browse character collections |
| Dependencies | 依赖项 | Show related assets |
| Import to Project | 导入项目 | Copy assets into the active project |

This changes the displayed interface and built-in collection labels. Asset names, package paths, tags and notes stay as entered.

## Walkthrough · One material and four textures

These screenshots show the English editor. Open any image for a closer look. The library path is an example.

### Connect and explore

Open Vault from **Tools** and select the root containing `Content`, `Meta` and `library.db`. Collections group assets by use, while Folders follows the directory structure.

| 01 · Open Vault and connect | 02 · Explore the browser |
|:---:|:---:|
| [![Open Vault and connect](media/walkthrough/01.png)](media/walkthrough/01.png) | [![Explore the browser](media/walkthrough/02.png)](media/walkthrough/02.png) |

### Publish and inspect

Right-click the material in the Content Browser and choose **Send to LumScena Vault**. Selecting just `M_PBR` brings four textures into Upload Preview. Review the selection, choose a collection and add tags.

| 03 · Check the upload | 04 · Inspect the material |
|:---:|:---:|
| [![Check the upload](media/walkthrough/03.png)](media/walkthrough/03.png) | [![Inspect the material](media/walkthrough/04.png)](media/walkthrough/04.png) |

### Preview and import

Double-click an entry to inspect its local copy in a read-only UE HDRI scene. Supported types include static and skeletal meshes, skeletons, materials, material instances and Actor Blueprints. **Alt + left drag** orbits, middle drag pans and the wheel zooms.

In the destination project, show **Dependencies**, then choose **Import to Project** and check paths. Import library-only assets before previewing them in 3D. Back up local changes before overwriting.

| 05 · Read-only HDRI preview | 06 · Review dependencies and import |
|:---:|:---:|
| [![Read-only HDRI preview](media/walkthrough/05.png)](media/walkthrough/05.png) | [![Review dependencies and import](media/walkthrough/06.png)](media/walkthrough/06.png) |

## A chair, from one project to another

1. **Connect a library.** Open **Tools → LumScena Vault**. Set **Library Root** to the shared root folder. Use the same **Stable Path Prefix** as the source project.
2. **Publish a selection.** In the Content Browser, right-click an Actor Blueprint and choose **Send to LumScena Vault**. Review the dependency list and any changes before confirming.
3. **Find it again.** Press **Ctrl + K** in Vault to search names, paths, tags and notes. Try a material keyword such as `oak`. Switch between Collections and Folders to browse by purpose or source path.
4. **Review references.** In **Dependencies**, follow **Depends On** to see what the selected entry uses. Follow **Referenced By** to see which other assets in the library rely on it.
5. **Import.** Select **Import to Project**. Check the destination package paths before accepting any changes. Existing project assets may share those paths.

![Search by material keyword](media/search.png)

## What you can organize

- Static meshes and Actor Blueprints
- Materials, material instances and textures
- Skeletal meshes, skeletons and physics assets
- Animation sequences, animation Blueprints, montages, blend spaces and poses
- PCG graphs and graph instances in projects with the required plugins

![Browsing the material collection](media/materials.png)

**Working across libraries?** Choose **Export as Package** to collect an asset and its dependencies into a `.lumvault` file. Compare it with the destination library before importing.

[Browse in list view](media/list.png) · [Inspect dependencies](media/details.png)

## Access

This public repository contains documentation, screenshots and a product video. Source code, installers, and project assets are private. If you already have an authorized Windows build, close Unreal Editor and extract the plugin to `YourProject/Plugins/LumScenaVault/`. Enable **LumScena Vault** in **Edit → Plugins** and restart the editor.

For support, include the engine version, plugin version, expected behavior and steps to reproduce. Remove private paths and project data before posting.
