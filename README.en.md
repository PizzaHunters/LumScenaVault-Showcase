![LumScena Vault — a shared asset library for Unreal Engine](media/cover.svg)

[简体中文](README.md)　/　**English**　 · 　[操作指南](docs/guide.md)　 · 　[Report an issue](https://github.com/PizzaHunters/LumScenaVault-Showcase/issues)

# LumScena Vault

Find a prop from another Unreal project, inspect its materials and dependencies, and bring it into your current project without leaving the editor.

## A 91-second product tour

[![Watch the LumScena Vault landscape tour](media/video/LumScena-Vault-Cover.png)](https://raw.githubusercontent.com/PizzaHunters/LumScenaVault-Showcase/main/media/video/LumScena-Vault-16x9.mp4)

**[Download the video (MP4)](https://raw.githubusercontent.com/PizzaHunters/LumScenaVault-Showcase/main/media/video/LumScena-Vault-16x9.mp4)** · Mandarin narration and Chinese captions · 01:31

## Library view

![Library overview with collections, asset tiles and the details inspector](media/library.png)

**Tested environment** — Unreal Engine 5.8.4, Windows x64, LumScena Vault 1.1.0. Screenshots show the editor running with illustrative catalog entries and original sample renders.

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

This public repository contains product documentation and screenshots only. Source code, installers, and project assets are private. If you already have an authorized Windows build, close Unreal Editor and extract the plugin to `YourProject/Plugins/LumScenaVault/`. Enable **LumScena Vault** in **Edit → Plugins** and restart the editor.

For support, include the engine version, plugin version, expected behavior and steps to reproduce. Remove private paths and project data before posting.
