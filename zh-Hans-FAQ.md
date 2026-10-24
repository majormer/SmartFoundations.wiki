[English](FAQ) · [Deutsch](de-FAQ) · [Español](es-FAQ) · [Français](fr-FAQ) · [Italiano](it-FAQ) · [日本語](ja-FAQ) · [한국어](ko-FAQ) · [Polski](pl-FAQ) · [Português (Brasil)](pt-BR-FAQ) · [Русский](ru-FAQ) · [Türkçe](tr-FAQ) · [简体中文](zh-Hans-FAQ) · [繁體中文](zh-Hant-FAQ) · [Български](bg-FAQ) · [Magyar](hu-FAQ) · [Norsk](no-FAQ) · [Українська](uk-FAQ) · [Tiếng Việt](vi-FAQ) · [العربية](ar-FAQ) · [فارسی](fa-FAQ) · [ไทย](th-FAQ)

# 常见问题

本常见问题依据当前 Smart! 行为及重建时期的常见 Discord 提问整理，起点是 2025 年 10 月 21 日面向 Satisfactory 1.1 的公开发布。

Smart! 分阶段重建。如果你记得 2025 年末某功能缺失，它可能已经恢复。

## Smart! 恢复到旧版 Smart 了吗？

是的。原始 Smart 功能集已恢复，但在重建期间逐项回归。之后的一些版本还加入了原始 Smart 从未有过的新功能。

这些功能并非直接照搬。每项回归时都经过审查，针对当前 Satisfactory／Unreal 版本重建，并且经常得到改进。例如自动连接已不再只是恢复旧的直线传送带行为：Smart! 现在生成正确的传送带样条，自动连接系列还扩展到了管道和电力。

- 2025 年 10 月 21 日：Smart! 携网格缩放、间距、台阶、交错、HUD、箭头和按键绑定支持回归。
- 2025 年 11 月 18 日：传送带自动连接回归。
- 2025 年 11 月 22–25 日：管道和电力自动连接相继加入。
- 2025 年 12 月 13 日：延伸回归。
- 2026 年 2 月 21 日：新增 Smart 升级和 Smart 拆除。
- 2026 年 2 月 23 日：新增缩放延伸，以原始 Smart 不支持的方式结合缩放与延伸。
- 2026 年 5 月 3 日：增强版 Smart 恢复加入可分享预设和延伸拓扑恢复。

如果旧评论称“Smart 还没有延伸”或“尚不支持管道”，请查看日期。重建期间的某个阶段确实如此，但当前版本已经不同。

## 原始 Smart 还有功能未恢复吗？

没有。就原始 Smart 功能集而言，当前 Smart! 已恢复玩家熟悉的主要功能：缩放、变换、自动连接、延伸、恢复式预设以及配套镜头支持。

最后一项大型功能——专用服务器多人游戏——已在 32.0.0 发布。

## Smart! 是作弊模组吗？

不是。Smart! 使用普通 Satisfactory 建筑和正常材料成本。

此模组旨在消除重复放置操作，而非绕过进度。它应只建造你可手动放置的内容，共享预设在导入或应用前会检查你当前的解锁状态。

## 能从存档中移除 Smart! 吗？

Smart! 的设计会留下原版建筑。工厂存档不应依赖 Smart 专属自定义建筑才能加载。

更改任何模组配置前请先保存。如果使用了 Smart Camera，需单独移除该配套模组。

## Smart! 支持多人游戏吗？

支持。Smart! 可用于专用服务器（Windows 和 Linux）的多人游戏。缩放、自动连接、延伸、Smart 行走、Smart 升级、Smart 恢复和 Smart 拆除等全部功能均可在客户端使用，并按正常建造成本计费。Smart! 放置的所有内容都是标准同步建筑，其他玩家可以看见、使用和拆除。

在服务器和所有客户端安装相同的 Smart! 版本；模组管理器会保持版本匹配。多人游戏支持比单人更新，因此如果会话中的行为与单人不同，请报告。参阅[兼容性与多人游戏](zh-Hans-Compatibility-and-Multiplayer)。

## Smart! 支持 Satisfactory 1.2 吗？

Smart! 35.0.0 面向 Satisfactory 1.2.4 / CL 502094 或更新版本及 SML 3.12.x。不支持旧游戏版本；请同时更新游戏和模组。

## 更新至 1.2 后，为什么专用服务器不加载 Smart!？

从 Satisfactory 1.2 起，除 SML 外的每个模组都必须位于 `FactoryGame/Mods/GameFeatures/`，而非 1.1 使用的平铺式 `FactoryGame/Mods/` 目录。Satisfactory Mod Manager 在将模组更新至 1.2 时会自动移到新文件夹，但如果你手动部署专用服务器（自行复制文件，而非让模组管理器管理服务器），此移动不会自行发生。服务器继续在旧位置查找，导致模组无法加载，依赖它的配套模组（例如 Smart Camera）也会失败。

解决方法：在服务器上手动将 `Mods/SmartFoundations` 移到 `Mods/GameFeatures/SmartFoundations`（缺少 `GameFeatures` 文件夹时请创建），或让模组管理器负责服务器部署，这样每次更新都会自动完成。

## 为什么控制没有反应？

先检查简单事项：

- 正在手持建造枪。
- 当前有活动的建筑全息预览。
- 控制仍绑定在选项 > 按键绑定 > “Smart! 模组控制”下。
- 没有在搜索框或其他界面中输入文字。
- 所选建筑受你尝试使用的 Smart 功能支持。

Smart! 还为许多操作显示建造枪按键提示，这些提示会遵循当前按键绑定。

## 为什么滚轮执行旋转而不是缩放？

这是正常行为。除非 Smart 模式或修饰键处于活动状态，否则 Smart! 会将鼠标滚轮留给原版旋转。

默认鼠标滚轮修饰键：

- 按住 `X` 调整 X。
- 按住 `Z` 调整 Y。
- 按住 `X + Z` 调整 Z。
- 按住 `;` 调整间距。
- 按住 `I` 调整台阶。
- 按住 `Y` 调整交错。
- 按住 `,` 调整旋转。

若更喜欢可见控件，也可用 `K` 打开 Smart 面板。

## 为什么 `K` 打开升级面板而不是 Smart 面板？

Smart! 使用 `K` 打开面板类控制，但具体面板取决于手持物品。

K 打开共用窗口，其任务随手持建筑变化。管道、传送带或电线默认可进入升级；垂直传送带也支持缩放。铁轨和载具路径默认进入行走。请使用可用标签页；不可用任务会说明所需条件。

电线杆和墙壁接电桩会特意继续打开 Smart 面板，以便缩放。要升级它们，请手持电线打开 Smart 升级，或使用面板扫描模式。

## 可以锁定或微调 Smart 网格吗？

可以。Smart! 兼容 Satisfactory 原版锁定与微调。锁定父全息预览（默认 `H`）并用方向键微调，整个 Smart 网格会跟随父项移动，副本也会一起移动。锁定时的原版悬浮同样有效。（微调和悬浮是原版建造枪功能，并非 Smart! 功能；Smart! 只是让网格跟随已锁定的父项。）

Smart! 还有**自动锁定**设置，在修改网格后自动锁定全息预览，防止大预览漂移。可用原版锁定键解除。

## Infinite Nudge 问题是什么？

**已在 v33.2.0 修复。**旧版 Smart! 与 Infinite Nudge 存在冲突：按住 Smart! 修饰键（X/Z）缩放网格时，可能同时旋转全息预览，因为 Infinite Nudge 把 Smart! 对建筑的临时锁定理解为“可以滚轮旋转”。自 v33.2.0 起，Smart! 只在实际管理建筑时接管滚轮（按住修饰键，或自动锁定固定缩放后的网格时）。自行锁定的建筑仍可像往常一样使用 Infinite Nudge。

若使用 v33.2.0 或更新版本，安装 Infinite Nudge 或其他建造枪模组后仍出现异常滚轮／旋转行为，请报告；那是新的冲突，并非上述问题。

## 为什么自动连接跳过传送带、管道或电力？

自动连接只会建造它判断有效的连接。

跳过连接的常见原因：

- 全局或对应连接类型的自动连接已禁用。
- 双击 `Num 0` 触发了本次会话禁用。
- 所选等级未解锁、不可用或并非预期等级。
- 接口距离太远。
- 角度不符合原版传送带、管道或电线放置规则。
- 电线杆没有空闲连接槽。
- 建筑的接口布局尚不能被 Smart! 安全识别。

用相同部件试一个小型布局。如果小布局可行，问题通常是距离、角度、接口方向或电线杆容量。

## 为什么延伸不启动？

延伸需要有效来源及匹配的手持建筑。

检查以下事项：

- 已启用延伸。
- 手持建筑与瞄准建筑为同一类型。
- 来源是生产建筑或受支持的延伸目标。
- 来源布局在延伸方向有足够空间。
- 相连传送带、管道或电力部件构成 Smart! 可安全复制的布局。
- 未通过双击 `Num 0` 临时禁用自动连接和延伸。

一些部件在延伸推出后才获得支持。例如电线杆、地板孔、墙洞、阀门和泵是在首个延伸版本之后改进的。

## 延伸可以缩放吗？

可以。缩放延伸于 2026 年 2 月 23 日推出。

对有效来源激活延伸，然后用 X/Y 缩放添加副本和行。Z 缩放添加垂直层，Z 间距设置楼层间隔。每层重复水平模块；Smart! 不会自动连接楼层间的传送带或管道。

## Smart! 能建造转弯或爬坡的连续传送带和管道吗？

可以。Smart 行走可铺设一条转弯、爬坡并通往目标的相连传送带或管道，而非直线均匀网格。

手持堆叠式传送带立架（传送带）或堆叠式管道立架（管道），按 `K` 打开 Smart 面板，再选**行走**标签。用现有缩放控制使前端区段逐段前进，然后使用建造枪一次建成整条线路，按正常材料成本计费。

单人游戏和专用服务器客户端均可使用。请参阅 [Smart 行走](zh-Hans-Smart-Walking)。

## 为什么不支持采矿机或某些特殊建筑？

Smart! 专注于能够安全重复放置而不改变游戏规则的内容。

采矿机等资源开采设施受到限制，因为其放置取决于世界中固定的资源节点。

抽水站支持水平缩放、延伸和恢复，每个子项均需经过水深与地形验证。垂直缩放仍禁用。采矿机可用 Smart 升级在其原版资源节点上升级。一些其他特殊建筑因放置依赖吸附点、世界状态或无法像普通工厂建筑一样安全复制的原版行为而受到限制。

## Smart 升级安全吗？

Smart 升级为批量升级设计，但大型传送网络十分复杂。

对于传送带和垂直传送带，当前版本比早期 Smart 升级更谨慎地重建相连传送线路。但进行超大规模升级前仍请存档，并在升级完成后给游戏一点处理时间。

诊断面板曾是早期版本用于修复损坏存档的临时工具，现在已不再提供。包含该工具的旧版 Smart! 不兼容 Satisfactory 1.2。

如果发生崩溃或传送带停滞，请说明所用升级模式、网络大致规模、Smart! 版本，以及保存／重新加载后问题是否仍存在。

## 什么是 Smart 拆除？

Smart 拆除会将 Smart! 一起放置的建筑组成一组，让你像拆除已放置蓝图一样一次拆除整组。

使用游戏的蓝图拆除模式选择并移除该组。

## Smart Camera 是 Smart! 的一部分吗？

Smart Camera 是配套模组。

它提供用于精确建造的画中画建造镜头。Smart Camera 2.0.0 或更新版本支持独立建造枪视角、多镜头视图和实时布局编辑。同时使用两个模组时，请使用 Smart! 35.0.0 或更高版本及 Smart Camera 2.0.0 或更高版本。

Smart Camera 默认控制：

- `[` 切换镜头模式。
- 按住 `]` 并使用鼠标滚轮缩放。
- `F8` 打开共用 HUD／镜头布局编辑；完成／锁定会保存待提交的更改。

“所有存档”的镜头编辑也会应用到该镜头已有的存档覆盖设置；“此存档”只影响当前世界。HUD 外观始终全局作用于本地安装。参阅 [Smart Camera](zh-Hans-Smart-Camera)。

## 缺陷报告应包含什么？

请提供足够细节，让其他人能重现设置：

- Smart! 版本。
- SML 与游戏版本。
- 单人、主机、客户端或专用服务器。
- 当时手持的确切建筑。
- 涉及功能：缩放、自动连接、延伸、Smart 升级、恢复或 Smart Camera。
- 相关时提供网格大小和间距。
- 截图或短视频。
- 若有，提供崩溃报告或日志。
- 是否安装 Infinite Nudge、Infinite Zoop 或其他建造枪模组。

对于延伸或自动连接问题，请附上放置前来源布局的截图。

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
