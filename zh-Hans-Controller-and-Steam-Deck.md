[English](Controller-and-Steam-Deck) · [Deutsch](de-Controller-and-Steam-Deck) · [Español](es-Controller-and-Steam-Deck) · [Français](fr-Controller-and-Steam-Deck) · [Italiano](it-Controller-and-Steam-Deck) · [日本語](ja-Controller-and-Steam-Deck) · [한국어](ko-Controller-and-Steam-Deck) · [Polski](pl-Controller-and-Steam-Deck) · [Português (Brasil)](pt-BR-Controller-and-Steam-Deck) · [Русский](ru-Controller-and-Steam-Deck) · [Türkçe](tr-Controller-and-Steam-Deck) · [简体中文](zh-Hans-Controller-and-Steam-Deck) · [繁體中文](zh-Hant-Controller-and-Steam-Deck) · [Български](bg-Controller-and-Steam-Deck) · [Magyar](hu-Controller-and-Steam-Deck) · [Norsk](no-Controller-and-Steam-Deck) · [Українська](uk-Controller-and-Steam-Deck) · [Tiếng Việt](vi-Controller-and-Steam-Deck) · [العربية](ar-Controller-and-Steam-Deck) · [فارسی](fa-Controller-and-Steam-Deck) · [ไทย](th-Controller-and-Steam-Deck)

# 手柄与 Steam Deck（实验性）

> ⚠️ **实验性／社区贡献。**Smart! 为键盘和鼠标设计，没有
> 官方手柄*按键绑定*；你需要通过 **Steam Input**（Steam 为各游戏提供的
> 手柄布局编辑器）映射按键。从 **34.2.0** 起，模组提供了一个面向手柄的设置：
> **点按切换变换模式**（见下文），让 Steam Input 径向菜单可以直接控制
> Smart! 模式。欢迎在
> [Discord](https://discord.gg/SgXY4CwXYw) 的 #help 频道反馈并分享更好的布局。

## 为什么不会产生冲突

Satisfactory 原版建造模式仅使用**面部按钮、扳机、方向键和摇杆**。
Steam Deck 最实用的操作区域因此**完全空闲**：两个**触控板**、全部四个
**背键**（L4/L5/R4/R5）和**陀螺仪**。将所有 Smart! 绑定放在这些闲置区域，
保留原版按钮，即可让 Smart! 与正常建造和移动**零冲突**。

> 如果设置后原版手柄操作“失效”，几乎总是因为
> Steam Input 中重新映射了某个*原版*按钮，而非模组导致。让 ABXY、扳机和方向键
> 保持默认，只为触控板、背键和陀螺仪添加 Smart! 绑定。

## 最重要的一个绑定：Smart 面板

最实用的设置是**将一个按钮绑定到 Smart 面板**（默认键 `K`）。
面板是完整的屏幕表单，可用摇杆和 `A` 操作，包含 Smart! 的**所有**
功能——各轴缩放、间距、台阶、交错、旋转、配方、恢复及开关——
**完全不必按住按键**。即使不做其他设置，单这一项也能让你用手柄使用 Smart!。

## Smart! 35 任务导航

同一个 `K` 绑定现在会打开共用的缩放／行走／升级／恢复窗口。可用任务取决于手持建筑。请保留指针映射，以操作任务标签、数值控件和小帮助按钮。需要 HUD/Camera 布局编辑器时可绑定 `F8`。这些新增功能不会替代现有 Steam Input 布局；手柄支持仍处于实验阶段。

## 推荐的 Steam Deck 布局

| 操作区域 | Smart! 绑定 |
|---|---|
| **R5**（背键） | **Smart 面板**——键盘 `K`（访问所有功能） |
| **L4**（按住） | X 轴修饰键——按住键盘 `X` |
| **L5**（按住） | Y 轴修饰键——按住键盘 `Z` |
| **L4 + L5**（同时按住） | Z 轴——同时按住 `X`+`Z` |
| **R4**（按住） | 批量拆除——按住 `Left Ctrl` |
| **右触控板——滑动** | 模拟鼠标滚轮 → 调整所按住的轴／当前模式（无模式时执行原版旋转） |
| **左触控板——径向菜单** | 数字键盘：`Num 8`/`Num 5`（X ±）、`Num 6`/`Num 4`（Y ±）、`Num 9`/`Num 3`（Z ±）、`Num 0`（切换轴）、`Num 1`（切换箭头） |
| **右触控板——按下** | “Smart 模式”径向菜单：`;` `I` `Y` `,` `U`——启用**点按切换变换模式**后，每次选择会保持对应模式（见下文） |
| **陀螺仪**（*可选*） | 用鼠标瞄准进行精细建造枪定位 |

仅用背键和两个触控板，就能完成：离散缩放（左触控板径向菜单）、连续
缩放（背键加右触控板滚轮）、切换轴、切换箭头、批量拆除，以及通过 R5 的
面板访问所有其他功能。原版移动和建造控制保留在普通按钮上。

## 分步设置（Steam Input）

1. 在 Steam 中选择 Satisfactory → **⚙（控制器设置）** → **编辑布局**。
2. 从内置的**游戏手柄**模板开始，保留原版建造控制。
3. 为建造动作集启用**背部握把按钮**。
4. 设置背键：**R5** → `K`；**L4** → `X`（按住）；**L5** → `Z`（按住）；**R4** → `Left Ctrl`
   （按住）。（同时按 L4 + L5 会自然发送 `X`+`Z`，即 Z 轴。）
5. **左触控板** → 添加含 8 项的**径向菜单**，绑定 `Num 8`、`Num 5`、`Num 6`、`Num 4`、
   `Num 9`、`Num 3`、`Num 0`、`Num 1`。标签设为 X+、X−、Y+、Y−、Z+、Z−、切换轴、箭头。
6. **右触控板** → 将**触摸**行为设为**鼠标滚轮**（用于实时缩放和
   数值调整）。也可将**按下**行为设为第二个模式径向菜单（见下文）。
7. *（可选）*将**陀螺仪**设为“作为鼠标”，通过按钮或触控板触摸启用，用于精细瞄准。
8. **保存**；也可**导出／发布**为社区布局，供其他玩家使用。

## 手柄变换模式：点按切换

Smart! 的变换**模式**——间距（`;`）、台阶（`I`）、交错（`Y`）、旋转（`,`）、
配方（工厂上的 `U`）——通常**按住启用**：滚动时需一直按住对应键。
Steam Input 径向菜单选择只是瞬间*点按*，无法帮你一直按住按键。因此
提供了**点按切换变换模式**设置*（模组 → Smart! →
建筑行为，默认关闭；于 34.2.0 加入——
[问题 #482](https://github.com/majormer/SmartFoundations/issues/482)）*。

启用该设置后：

- **点按一次模式键** → 模式**开启**并保持。滚动右触控板
  （鼠标滚轮）进行调整；数字键盘径向菜单的 `Num 0` 仍可切换该模式的轴／目标。
- **再次点按同一键** → 模式**关闭**，全息预览解锁。
- **点按其他模式键** → 直接**切换**模式，恰好适合“Smart 模式”
  径向菜单。一个包含 `;` `I` `Y` `,` `U` 的径向菜单即可逐次点按操作全部模式。
- HUD 会像按住按键时一样显示当前模式，让你始终知道
  滚动将修改什么。

以下操作始终会解除保持的模式，以免被困在某模式中：收起建造枪、
离开建造模式、切换为**不同建筑**或打开任意 Smart! 面板。
放置建筑后继续使用*同一种*建筑会保留模式，
如同放置期间一直按住按键一样。

需要了解的几点限制：

- `U` 仅在**工厂**上保持（配方模式）。在分离器／合并器、连接器、支架和
  电线杆上，`U` 打开自动连接设置导航，仍需按住使用；如经常操作此界面，可绑定到
  可按住的背键（或使用包含所有这些功能的 Smart 面板）。
- 此设置**关闭**时，一切行为与以往完全相同：按住使用，以及
  快速重新点按当前按住的键来切换目标。（点按切换模式下，再次点按会退出
  模式；请用左触控板径向菜单的 `Num 0` 切换目标。）
- **若感觉不对，直接关闭此设置即可**；它完全独立，
  经典按住行为会立即恢复。之后请在 #help 告诉我们遇到的情况。

**Smart 面板**（R5 → `K`）始终是无需额外设置的替代方案：所有模式和数值都在同一
表单中，无需按住或保持模式，无论此设置状态如何都可使用。

## 初代 Steam Controller 方案

初代 Steam Controller 仅有**两个**握把背键、一个摇杆和两个触控板（左
触控板可按下），因此更依赖面板：

- **左握把键** → `X`（轴修饰键） • **右握把键** → `K`（Smart 面板）
- **左触控板（按下径向菜单）** → 数字键盘数字菜单（同上）
- **右触控板** → 鼠标滚轮（实时调整）；它本身已是“鼠标”触控板
- 使用**模式切换**（按住左握把键）提供第二个径向菜单，包含模式键和 `Left Ctrl`
  拆除

## 已知小问题

- **输入提示可能闪烁**，在手柄与键盘／鼠标图标间切换：Smart! 绑定是
  Steam Input 发送的键盘按键，因此 Satisfactory 识别为“混合”输入。仅影响外观。
- **触控板滚动可能跳变**（上下翻转），取决于鼠标滚轮设置；
  可降低滚轮灵敏度，或将触控板设为滚轮*区域*而非
  滑动。我们正在考虑方向滑动替代方案。
- 发现其他问题？请在 #help 告诉我们，本页会根据反馈更新。

## 致谢

本方案由社区开创，特别感谢 **BartekS**，其 `Smart! combos` Steam 布局和
实验形成了上述映射；也感谢 **The teacher** 推动了 Steam Deck 上的大型工厂
玩法。如果你做出了更好的布局，请在 #help 分享。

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
