[English](Smart-Upgrade) · [Deutsch](de-Smart-Upgrade) · [Español](es-Smart-Upgrade) · [Français](fr-Smart-Upgrade) · [Italiano](it-Smart-Upgrade) · [日本語](ja-Smart-Upgrade) · [한국어](ko-Smart-Upgrade) · [Polski](pl-Smart-Upgrade) · [Português (Brasil)](pt-BR-Smart-Upgrade) · [Русский](ru-Smart-Upgrade) · [Türkçe](tr-Smart-Upgrade) · [简体中文](zh-Hans-Smart-Upgrade) · [繁體中文](zh-Hant-Smart-Upgrade) · [Български](bg-Smart-Upgrade) · [Magyar](hu-Smart-Upgrade) · [Norsk](no-Smart-Upgrade) · [Українська](uk-Smart-Upgrade) · [Tiếng Việt](vi-Smart-Upgrade) · [العربية](ar-Smart-Upgrade) · [فارسی](fa-Smart-Upgrade) · [ไทย](th-Smart-Upgrade)

> 共用截图展示的是英文界面。

# Smart 升级

Smart 升级帮助你在解锁更好等级后替换旧基础设施。

需要升级大量传送带、垂直传送带、管道或电线杆，又不想逐个手动替换时使用。

## 可升级的内容

| 类型 | 支持情况 |
|------|-----------|
| 传送带 | 支持，Mk1–Mk6 |
| 垂直传送带 | 支持，Mk1–Mk6 |
| 管道 | 支持，Mk1–Mk2 |
| 电线杆 | 支持，Mk1–Mk3 |
| 墙壁接电桩 | 支持，Mk1–Mk3 |
| 采矿机 | 仅升级；保留原版资源节点 |
| 输电塔 | 仅用于扫描／遍历上下文 |

## 基本流程

1. 手持支持的建筑打开 **K → 升级**。传送带、管道和电线可直接打开此任务。
2. 选择扫描模式。
3. 扫描附近物体或相连网络。
4. 选择类别和目标等级；网络扫描时还可选择单一来源等级，只升级该等级。
5. 检查材料成本。
6. 执行升级。

手持电线杆和墙壁接电桩仍打开普通 Smart 面板，以便缩放。升级它们时，请手持电线打开 Smart 升级，或使用扫描模式。

## 扫描模式

Smart 升级可扫描：

- 你周围一定半径。
- 用半径 `0` 扫描全图。
- 从锚点建筑开始的相连网络。

想升级一条传送带、管道或电网而不影响附近无关物体时，网络遍历十分有用。对于**网络**，按**选择目标**，然后在面板外点击世界中的目标建筑。面板本身不会穿透点击。一次目标点击完成选择；Escape 取消。无效命中保留旧目标。选择新目标会清除旧扫描和报价，因此升级前请重新扫描。手持等级不会决定目标网络。遍历沿管道穿过十字和 T 形连接器，并在升级后刷新。

## 指定来源与目标等级

网络扫描列出相连线路中发现的等级，让你选择升级哪些：

- 点击具体等级，例如 **Mk.2**，只将**该等级**升级到目标。可把 Mk.2 传送带升为 Mk.3，而不动 Mk.4。
- 选择**所有等级**，将所有与目标不同的传送带、垂直传送带或管道变为所选等级。这可在同一线路中同时升级某些等级并降级另一些等级。

这与半径扫描已有的等级控制一致。

## 降级物流设施

选择已解锁的较低目标等级，可降级传送带、垂直传送带或管道。具体来源等级行只改变该等级；**所有等级**改变所选网络中每个不同的物流等级。

电线杆和墙壁接电桩仍只能升级，即使选择所有等级也一样。降级使用下述相同的替换成本与返还计算。

## 成本与返还

Smart 升级计算新物品成本并扣除旧物品返还。它按正常偏好使用背包和中央存储。

若返还材料溢出，Smart! 可在你附近生成拆除箱。

## 保留拆除组

**保留拆除组**默认开启。受支持的替换保留原来的 Smart 组，包括仅一座建筑的组。在蓝图设计器内保留原版设计器归属。关闭该选项会跳过 Smart 成员关系转移，不会剥离原版替换已保留的归属。

采矿机及电力／容量类建筑仅可升级。物流降级仍适用于传送带、垂直传送带和管道。替换遭拒或资源不足时，原建筑保持原位。

## 传送系统提醒

Smart! 协调传送带和垂直传送带的替换，涉及原生传送带所有权和物品传输。现有货物属于替换操作；不得复制或丢弃。预检失败会使原始建筑保持不变。一旦建造开始，不完整或取消的操作并不保证完全回滚。如果 Smart! 报告操作尚未完成，请检查结果并在重试前保留游戏日志。保存/重新加载并不是保证的修复方法。

## 游戏内示例

![选定的半径结果在升级前显示目标等级和材料结算。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-materials.png)

选定的半径结果在升级前显示目标等级和材料结算。

![网络升级已选择现有传送带并显示扫描结果。扫描不消耗材料。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-network.png)

网络升级已选择现有传送带并显示扫描结果。扫描不消耗材料。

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
