[English](Compatibility-and-Multiplayer) · [Deutsch](de-Compatibility-and-Multiplayer) · [Español](es-Compatibility-and-Multiplayer) · [Français](fr-Compatibility-and-Multiplayer) · [Italiano](it-Compatibility-and-Multiplayer) · [日本語](ja-Compatibility-and-Multiplayer) · [한국어](ko-Compatibility-and-Multiplayer) · [Polski](pl-Compatibility-and-Multiplayer) · [Português (Brasil)](pt-BR-Compatibility-and-Multiplayer) · [Русский](ru-Compatibility-and-Multiplayer) · [Türkçe](tr-Compatibility-and-Multiplayer) · [简体中文](zh-Hans-Compatibility-and-Multiplayer) · [繁體中文](zh-Hant-Compatibility-and-Multiplayer) · [Български](bg-Compatibility-and-Multiplayer) · [Magyar](hu-Compatibility-and-Multiplayer) · [Norsk](no-Compatibility-and-Multiplayer) · [Українська](uk-Compatibility-and-Multiplayer) · [Tiếng Việt](vi-Compatibility-and-Multiplayer) · [العربية](ar-Compatibility-and-Multiplayer) · [فارسی](fa-Compatibility-and-Multiplayer) · [ไทย](th-Compatibility-and-Multiplayer)

# 兼容性与多人游戏

Smart! 旨在与存档友好兼容。它放置普通的 Satisfactory 建筑，并收取正常材料成本。

## 支持的游戏版本

Smart! 35.0.0 面向 **Satisfactory 1.2.4 / CL 502094 或更新版本**以及 **SML 3.12.x**。安装前请更新游戏和模组加载器。不支持较旧的游戏版本。

同时安装 Smart Camera 2.0 与 Smart! 35.0 时，必须成对更新至兼容版本。Camera 也可单独使用；Smart 的建造工具不依赖 Camera。镜头偏好和 HUD 外观属于各个本地玩家，不会作用于服务器上的所有人。

## 存档安全

移除 Smart! 后，它放置的建筑应当仍为普通 Satisfactory 建筑。你将失去 Smart! 的便利工具，但工厂存档应仍可加载。

## 其他模组

Smart! 最适合配合以下内容使用：

- 原版建筑。
- 行为与普通 Satisfactory 建筑相同的模组建筑。
- 标准放置和全息预览行为。

部分模组或特殊建筑可能需要 Smart! 明确支持后才能正确缩放。

## 多人游戏

Smart! 可在专用服务器的多人游戏中使用。所有 Smart! 功能——网格缩放、自动连接（传送带、管道和电力）、Smart 蓝图、延伸、Smart 升级、Smart 恢复和 Smart 拆除——均可在客户端使用，并按正常成本建造。Smart! 放置的一切都是标准且完整同步的游戏建筑：其他玩家能看到、使用和拆除它们，与手动建造的建筑一样。

- **专用服务器：**同时支持 Windows 和 Linux。
- **Smart 蓝图大小上限：**服务器上单次蓝图网格放置有上限（约数千座建筑，或数百条连接传送带/管道，以先达到者为准）。超限时 Smart! 会拒绝放置，HUD 会提示分段建造，网格保持可编辑以便调整。安全建造数据量限制同样适用于单人和监听服务器会话。关闭 [Smart 辅助](zh-Hans-Smart-Assistance)并重新选择配方，即可正常放置大型原版蓝图。
- **大型网格渐进建造：**确认大型缩放建造后，会在后台用短暂时间逐步完成，确保服务器仍能响应且不会有人因建造而断线。
- **服务器管理员注意：**请在服务器和所有客户端安装相同的 Smart! 版本。模组管理器会在更新时保持版本一致。
- **Smart Camera**（配套模组）也支持多人游戏。

多人游戏支持比单人游戏更新，因此如果某项功能在多人会话中的表现与单人不同，那就是缺陷。请在 GitHub 或 Discord 报告，并说明建造内容以及你是主机还是客户端。

每位玩家的会话辅助开关只影响自己的建造工具。远程延伸/恢复会将监听服务器主机的预览和设置与客户端操作分开处理。

## 仍在调查的已知报告

- 间歇性的雨水/拆除崩溃（[#514](https://github.com/majormer/SmartFoundations/issues/514)）；防护已有改进，但根本原因尚未解决。
通常不维护第三方建筑的间距配置。手动设置兼容的间距是一种变通办法，并不代表承诺支持另一模组的全部建筑。

报告这些问题时，请附上游戏/Smart!/SML 版本、你是主机还是客户端、布局和设置、其他已安装模组，以及可用时能够复现问题的存档或蓝图。

## 蓝图设计器

受支持的原版放置操作会保留设计器归属，使建筑在保存蓝图时被一同捕获。Smart 不会取消原版设计器限制：原版中在此处无效的建筑不会因 Smart 而变为有效。适用流程请参阅[支持的建筑](zh-Hans-Supported-Buildings)。

---

_最后更新：2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0（发布草稿）_

---

<!-- localized-navigation -->

**Smart!**

[首页](zh-Hans-Home) · [快速入门](zh-Hans-Quick-Start) · [视频与教程](zh-Hans-Videos-and-Tutorials) · [控制](zh-Hans-Controls) · [手柄与 Steam Deck](zh-Hans-Controller-and-Steam-Deck) · [Smart 面板与 HUD](zh-Hans-Smart-Panel-and-HUD) · [常见问题](zh-Hans-FAQ) · [功能图集](zh-Hans-Feature-Gallery) · [建筑图集](zh-Hans-Buildable-Gallery)

**功能**

[Smart 辅助](zh-Hans-Smart-Assistance) · [网格缩放](zh-Hans-Grid-Scaling) · [变换](zh-Hans-Transforms) · [自动连接](zh-Hans-Auto-Connect) · [垂直传送带辅助自动连接](zh-Hans-Lift-Assisted-Auto-Connect) · [垂直传送带网格](zh-Hans-Conveyor-Lift-Grids) · [抽水站](zh-Hans-Water-Extractors) · [蓝图](zh-Hans-Blueprints) · [延伸](zh-Hans-Extend) · [Smart 行走](zh-Hans-Smart-Walking) · [Smart 恢复](zh-Hans-Smart-Restore) · [Smart 升级](zh-Hans-Smart-Upgrade) · [Smart 拆除](zh-Hans-Smart-Dismantle) · [Smart Camera](zh-Hans-Smart-Camera) · [面向模组作者的镜头集成](zh-Hans-Smart-Camera-Integration)

**参考**

[术语表](zh-Hans-Glossary) · [支持的建筑](zh-Hans-Supported-Buildings) · [设置参考](zh-Hans-Settings-Reference) · [兼容性与多人游戏](zh-Hans-Compatibility-and-Multiplayer) · [常见问题](zh-Hans-FAQ) · [历史与致谢](zh-Hans-History-and-Credits) · [支持开发](zh-Hans-Support-Development) · [故障排查](zh-Hans-Troubleshooting) · [截图清单](zh-Hans-Screenshot-Checklist)
