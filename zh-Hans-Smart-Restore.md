[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> 共用截图展示的是英文界面。

# Smart 恢复

Smart 恢复保存你的 Smart! 设置，供以后复用、分享，或每次以相同方式再次放置整套工厂模块。在共用的 [Smart 面板](zh-Hans-Smart-Panel-and-HUD)中打开 **K → 恢复**。其两个子标签为**网格预设**和**模块**。

它回答了“我花了很久调好这个布局，怎么找回来？”这个问题。

![恢复任务中的网格预设和模块子标签](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## 网格预设

网格预设将 Smart 面板中的全部设置保存为带名称的预设，一键即可重新加载：

- 网格大小（X、Y、Z）。
- 间距、台阶、交错与旋转。
- 建筑及选定生产配方。
- 自动连接设置。

网格预设标签可用于：

- **从面板保存**——为当前面板设置命名并保存为预设。
- **加载到面板**——把已保存预设加载回面板，建造前微调或直接应用。
- **导出代码／导入代码**——以代码形式分享预设，或加载别人分享的预设。

每个预设都显示易懂的内容摘要（建筑、网格、变换、配方），方便一眼区分。

## 模块

模块捕获整个**延伸汇流布局**：一套相连的建筑及其传送带、管道、垂直传送带、分配器和电力，可重复放置。

- 预览或构建 Smart [延伸](zh-Hans-Extend) 后，它会位于选项卡顶部的 **延伸剪贴板** 中。**保存为模块** 会将该捕获的布局转换为命名的、可重用的模块。
- 使用 **加载模块** 加载已保存的模块以重建该布局：建造枪可以自动打开其源建筑，并显示实时预览，您可以 **盖章**（开火放置，可重复）并 **滚动缩放** 即时调整。
- 因为恢复的模块不像新的缩放延伸那样锁定在一侧，您可以在放置前沿其轴 **向任一方向重新缩放运行** —— 向一个方向滚动以向该方向增长，向另一个方向滚动以向另一方向增长。
- **导出代码 / 导入代码** 以与预设相同的方式共享模块。

每个模块显示部件摘要（传送带、管道、分配器等数量），让你了解将重建什么。

![模块选项卡展示了已捕获的构筑站布局及对应的保存条目，旁边是源建筑。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

模块选项卡展示了已捕获的构筑站布局及对应的保存条目，旁边是源建筑。

## 层与已保存模块

用**网格 Z**在更多楼层重复已保存模块，用 **Z 间距**调整楼层间隔。每层以正常材料成本重建捕获的工厂和基础设施。

缩放延伸后保存会捕获**一个完整模块**，以便在恢复中再次重复。若旧模块包含多余电线杆／电线或无法识别电线端点，请从可运行布局重新捕获。现有保存布局不会自动改写。

管道地板孔在正确楼层保留捕获的顶部和底部附着关系。电线保留每个接电桩表面及其可用槽位。超出正常游戏距离的电线会使恢复预览无效；建造前请缩小间距或调整布局。来源布局或材料报价发生变化时，也可能需要重新选择来源。

抽水站模块保持水平，且为每个子项验证水深和地形。关联路线支架保留捕获的放置状态。恢复不会允许任意复制其他模组的工厂建筑。

**加载到面板**加载可编辑的放置数值，不会建造已保存网格。**加载模块**使捕获布局进入待放置状态。建造前请阅读选中条目的摘要和材料报价。

## 面板与世界控制

使用 **K → 恢复**保存、选择、加载、导入或导出布局。加载后，用缩放面板或滚轮／数字键盘控制调整放置；HUD 显示结果网格与当前调整项。使用建造枪按显示成本建造。

若不重新打开面板就切换最近应用的恢复项，请按住 `U`，按 `Num 9` 选择下一个最近预设，或按 `Num 3` 返回。参阅[控制](zh-Hans-Controls)。

## 分享不会绕过进度

共享预设与模块在导入或应用前会检查当前解锁状态。如果需要尚未解锁的建筑、配方、传送带或管道等级、垂直传送带、分离器、合并器、电力部件或其他部件，Smart! 会拒绝，而非允许建造不能手动放置的内容。

这样可确保共享设置遵守规则：导入绝不会跳过进度。

## 传送带内容和完成度

保存的模块描述建造和设置；它们不会复制实时传送带货物。在放置前审查完整的材料报价。如果操作报告操作尚未完成，请在重试前检查已放置的内容；取消操作并不保证撤销已执行的建造。

## 另请参阅

- [延伸](zh-Hans-Extend)——模块标签捕获其汇流布局的功能。
- [Smart 面板与 HUD](zh-Hans-Smart-Panel-and-HUD)——恢复标签所在位置。
- [网格缩放](zh-Hans-Grid-Scaling)与[变换](zh-Hans-Transforms)——网格预设保存的内容。

---

_最后更新：2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[首页](zh-Hans-Home) · [快速入门](zh-Hans-Quick-Start) · [视频与教程](zh-Hans-Videos-and-Tutorials) · [控制](zh-Hans-Controls) · [手柄与 Steam Deck](zh-Hans-Controller-and-Steam-Deck) · [Smart 面板与 HUD](zh-Hans-Smart-Panel-and-HUD) · [常见问题](zh-Hans-FAQ) · [功能图集](zh-Hans-Feature-Gallery) · [建筑图集](zh-Hans-Buildable-Gallery)

**功能**

[Smart 辅助](zh-Hans-Smart-Assistance) · [网格缩放](zh-Hans-Grid-Scaling) · [变换](zh-Hans-Transforms) · [自动连接](zh-Hans-Auto-Connect) · [垂直传送带辅助自动连接](zh-Hans-Lift-Assisted-Auto-Connect) · [垂直传送带网格](zh-Hans-Conveyor-Lift-Grids) · [抽水站](zh-Hans-Water-Extractors) · [蓝图](zh-Hans-Blueprints) · [延伸](zh-Hans-Extend) · [Smart 行走](zh-Hans-Smart-Walking) · [Smart 恢复](zh-Hans-Smart-Restore) · [Smart 升级](zh-Hans-Smart-Upgrade) · [Smart 拆除](zh-Hans-Smart-Dismantle) · [Smart Camera](zh-Hans-Smart-Camera) · [面向模组作者的镜头集成](zh-Hans-Smart-Camera-Integration)

**参考**

[术语表](zh-Hans-Glossary) · [支持的建筑](zh-Hans-Supported-Buildings) · [设置参考](zh-Hans-Settings-Reference) · [兼容性与多人游戏](zh-Hans-Compatibility-and-Multiplayer) · [常见问题](zh-Hans-FAQ) · [历史与致谢](zh-Hans-History-and-Credits) · [支持开发](zh-Hans-Support-Development) · [故障排查](zh-Hans-Troubleshooting) · [截图清单](zh-Hans-Screenshot-Checklist)
