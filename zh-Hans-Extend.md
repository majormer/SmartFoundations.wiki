[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> 共用截图展示的是英文界面。

# 延伸

延伸用于复制已正常运行的部分。

你无需再建一排空机器，只需瞄准现有工厂模块，Smart! 就会预览该模块的下一个副本。

## 何时使用延伸

已建成以下内容时可使用延伸：

- 一台已连接传送带和电力的构筑站。
- 一段冶炼站生产线。
- 一个汇流模块。
- 一个已连接管道的生产区块。

然后让 Smart! 继续重复该布局。

## 基本用法

1. 手动建造一个可用模块，并在建造枪中装备相同建筑类型。
2. 打开 **K → 延伸**并按**选择来源**。
3. 在面板之外点击世界中的现有来源建筑。选择期间，兼容来源会高亮。**Escape** 取消选择；面板内点击仍操作界面。
4. 检查来源名称、捕获的附属对象和重复数量。用**更改方向**及放置控制调整预览。
5. 关闭面板，检查拟建副本与材料报价，然后使用建造枪正常建造。

选择来源不会建造任何东西。未命中时保留之前的预览。替换来源或较复杂的未建造布局时，丢弃前会要求确认。所选来源保持固定以便检查，直到取消放置、完成建造或更换配方。

**悬停快捷方式：**手持匹配建筑时，直接瞄准现有来源即可自动触发延伸。HUD 标明来源，并显示当前面板中的**延伸**按键。无需打开标签页即可继续使用此快捷方式。

兼容的工厂建筑和抽水站会提供此标签页。如果不可用，请先装备与来源匹配的建筑。

![延伸标签页在共用放置控制旁显示所选来源和捕获的附属对象。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

**延伸**标签页显示所选冶炼站和捕获的附属对象。**选择来源**用于选择另一个匹配建筑；**更改方向**修改延伸侧。现有网格与变换控制用于调整拟建副本。实体来源保持原位。

## 普通延伸示例

![现有冶炼站来源旁的一个活动延伸模块，包含复制的传送带和传送带支架。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

实体冶炼站是现有来源。青色冶炼站、传送带和支架为拟建副本；HUD 显示**延伸 1×1**。这是尚未建造的预览。

## 更改方向

延伸启用时，只要未按住其他 Smart 模式键，鼠标滚轮就会循环切换延伸方向。

## 面板、滚轮与键盘控制

通过 **K → 延伸 → 选择来源**明确启动，或使用悬停快捷方式。延伸标签页复用放置控制来调整网格数量、间距和支持的变换。也可使用与[网格缩放](zh-Hans-Grid-Scaling)相同的滚轮／数字键盘控制。未按住修饰键时，滚轮选择延伸方向。运行时 HUD 标明长度／行数和当前调整项，便于建造前确认将发生的变化。

## 缩放延伸

缩放延伸结合延伸与网格控制。需要同一模块的多个副本或多行布局时使用。

X 控制长度，Y 增加行数，**Z 控制垂直层数**。Z 间距调整楼层间距离。每层重复捕获的水平工厂和物流布局；Smart! 不会自动连接楼层间的传送带或管道。

间距、台阶和水平旋转可调整结果。建造前检查每一层。

### 缩放延伸示例

![同一现有冶炼站来源旁的三个活动缩放延伸模块。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

同一来源现在生成三个青色模块副本，包含其传送路线和支架。HUD 显示**延伸 3×1**，材料报价随副本数增加。实体来源保持原位。

## 抽水站

[抽水站](zh-Hans-Water-Extractors)支持水平延伸和恢复。每个子项都必须通过与缩放相同的水深和地形检查。此功能不会启用垂直抽水站网格，也不会允许其他资源开采设施自由放置。

## 延伸会复制什么

根据来源模块和当前支持情况，延伸可能复制：

- 建筑。
- 传送带和垂直传送带。
- 分离器和合并器。
- 管道和连接器。
- 关联的传送带地面、堆叠、墙面与天花板支架，以及管道地面、堆叠与墙面支架。
- 配方。
- 电力连接。

建造前务必检查预览。仅复制受支持且已连接的部分；附近对象不会自动成为模块的一部分。副本保留捕获的支架姿态和选定设置。

复制配方、能量碎片和索莫晶体使用放置玩家的背包。已安装的物品会保留；碎片或晶体不足时，复制的机器可能安装较少物品。

在监听服务器中，客户端的延伸或恢复将其设置和建造状态与主机手持预览分开。两名玩家应使用相同 Smart! 版本。

## 曲线和不完整操作

弯曲的延伸无法将模块放置回源或较早的副本上。如果 HUD 报告与较早副本重叠，请减少数量或更改旋转、间距或台阶。此检查可防止重复放置模块；它不是通用的碰撞检测器。

副本不会复制现有传送带上的货物。检查所列材料需求和生成的连接。如果操作报告操作尚未完成，请在重复操作前检查世界；已完成的部分可能会保留。

## 检查捕获的布局

延伸保留捕获的路线形状。重复前，除机器本体外也要检查整个相连模块：若重复间隔对该布局过小，来源中的长管道或传送带可能穿过相邻副本。

相连工厂布局示例见[功能图集](zh-Hans-Feature-Gallery)。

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
