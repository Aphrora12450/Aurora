# Aurora

国服 Dalamud 插件合集，由 Aphrora12450 维护。四个修改版插件统一在本仓库的 Release 中发布，源码分别保留在各自的 Fork 仓库中。

## 安装（国服）

在 Dalamud 的「设置 → 实验性功能 → 自定义插件仓库」中添加：

```
https://raw.githubusercontent.com/Aphrora12450/Aurora/main/pluginmaster.json
```

保存后打开 `/xlplugins` 搜索并安装或更新插件。此仓库只包含国服构建。

> 国际服请使用 [Aurora-Global](https://github.com/Aphrora12450/Aurora-Global)。

## 当前发布 v1.0.0

| 插件 | 插件版本 | 源码 | Release 文件 |
|---|---|---|---|
| HousingPos—Aurora | 1.3.3.0 | [Aphrora12450/HousingPos](https://github.com/Aphrora12450/HousingPos) | `HousingPos-v1.3.3.0.zip` |
| Burning Down the House—Aurora | 1.7.4.3 | [Aphrora12450/BDTHPlugin](https://github.com/Aphrora12450/BDTHPlugin) | `BDTHPlugin-v1.7.4.3.zip` |
| MakePlace Plugin—Aurora | 3.7.4.1 | [Aphrora12450/MakePlacePlugin](https://github.com/Aphrora12450/MakePlacePlugin) | `MakePlacePlugin-v3.7.4.1.zip` |
| Ice's Cosmic Exploration CN-1223 | 1.0.0.7 | [Aphrora12450/Ices-Cosmic-Exploration](https://github.com/Aphrora12450/Ices-Cosmic-Exploration) | `Ices-Cosmic-Exploration-1.0.0.7-zh-CN-CN-1223.zip` |

## 插件说明

- **HousingPos—Aurora**：自动保存/加载室内家具布局；新增 MakePlace 一键快速摆放联动；全界面汉化。
- **Burning Down the House—Aurora**：通过坐标移动家具，支持任意摆放、坐标轴、网格吸附；全界面汉化。使用 `/bdth` 打开窗口。
- **MakePlace Plugin—Aurora**：自动保存/加载室内外房屋布局，导入/导出 MakePlace 布局；提供 HousingPos 一键摆放接口；全界面汉化。使用 `/makeplace` 打开窗口。
- **Ice's Cosmic Exploration CN-1223**：宇宙探索采集辅助插件；简体中文汉化国服适配版。使用 `/ice` 或 `/icecosmic` 打开窗口。

HousingPos—Aurora 的 MakePlace 一键摆放需要同时安装这两个插件，并在自己房屋的室内进入旋转（Rotate）模式后，于 `/xhouse` 中勾选 MakePlace 再点击「一键摆放（MakePlace）」。

## 致谢

四个插件均基于原作者仓库修改，原作者和提交历史保留在对应的 Fork 仓库中：

- HousingPos 基于 [Bluefissure/HousingPos](https://github.com/Bluefissure/HousingPos) 修改（原作者：Bluefissure；修改者：极光）
- Burning Down the House 基于 [LeonBlade/BDTHPlugin](https://github.com/LeonBlade/BDTHPlugin) 修改（原作者：LeonBlade；修改者：极光）
- MakePlace Plugin 基于 [jawslouis/MakePlacePlugin](https://github.com/jawslouis/MakePlacePlugin) 修改（原作者：Jawslouis；修改者：极光）
- Ice's Cosmic Exploration 基于 [LeontopodiumNivale14/Ices-Cosmic-Exploration](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration) 修改（原作者：Ice / LeontopodiumNivale14；修改者：极光）
