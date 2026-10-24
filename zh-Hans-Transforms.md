[English](Transforms) · [Deutsch](de-Transforms) · [Español](es-Transforms) · [Français](fr-Transforms) · [Italiano](it-Transforms) · [日本語](ja-Transforms) · [한국어](ko-Transforms) · [Polski](pl-Transforms) · [Português (Brasil)](pt-BR-Transforms) · [Русский](ru-Transforms) · [Türkçe](tr-Transforms) · [简体中文](zh-Hans-Transforms) · [繁體中文](zh-Hant-Transforms) · [Български](bg-Transforms) · [Magyar](hu-Transforms) · [Norsk](no-Transforms) · [Українська](uk-Transforms) · [Tiếng Việt](vi-Transforms) · [العربية](ar-Transforms) · [فارسی](fa-Transforms) · [ไทย](th-Transforms)

> 共用截图展示的是英文界面。

# 变换

变换改变缩放网格的形状，让普通行列或矩形具有间隙、高度变化、偏移或弧线。

![变换后网格旁的间距、台阶和交错数值](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/transforms.png)

## 选择变换调整方式

打开 **K → 缩放 → 放置**，在 Smart 面板直接输入**间距（m）**、**台阶（m）**、**交错（m）**和 **Z 交错（m）**。下方**旋转**行设置每个副本的角度及 X/Y 累积选择器。即使启用相对于玩家的控制，面板仍保持网格 X/Y/Z 轴。

也可使用下述修饰键配合鼠标滚轮或数字键盘。调整时，运行时 HUD 显示当前变换、目标轴和数值；它不是独立数值输入面板。关闭**立即应用放置**时，面板几何编辑需等待**应用**。应用更新预览；使用建造枪才进行建造。

## 间距

间距在每个副本之间增加额外距离。

适用于：

- 需要传送带空间的机器行列。
- 有意留缝的地基。
- 更整洁的生产布局。

控制：

- 按住 `;`。
- 使用 `Num 8`、`Num 5` 或鼠标滚轮。
- 按 `Num 0` 切换 X、Y 和 Z 间距。

## 台阶

台阶逐行或逐列抬高或降低高度。

适用于：

- 阶梯状地基布局。
- 梯田式工厂。
- 坡道与装饰结构。

控制：

- 按住 `I`。
- 使用 `Num 8`、`Num 5` 或鼠标滚轮。
- 按 `Num 0` 切换 X 和 Y 高度步进。

## 交错

交错使行或层产生偏移。

适用于：

- 具有斜向外观的图案。
- 错位的机器行。
- 倾斜或成角度的多层布局。

控制：

- 按住 `Y`。
- 使用 `Num 8`、`Num 5` 或鼠标滚轮。
- 按 `Num 0` 在**堆叠**和**平面**交错类别间切换；重新点按 `Y` 切换同类方向（`Num 9` / `Num 3` 可直接跳至堆叠或平面）。

## 旋转

旋转沿水平弧线放置副本，每个副本的偏航角比前一个再增加一点。

适用于：

- 弯曲墙壁。
- 圆形地基图案。
- 装饰弧线。

控制：

- 按住 `,`。
- 使用 `Num 8`、`Num 5` 或鼠标滚轮设置每个副本的角度。
- 按 `Num 0`（或使用 **Smart! 面板旋转行中的 X/Y 选择器**），选择旋转沿哪个网格轴累积：
  - **X**（默认）——旋转沿列累积，使**纵向延伸**形成弯曲。
  - **Y**——旋转沿行累积，使**各行**绕垂直方向呈扇形展开。

网格旋转生成水平偏航弧线，不提供垂直拱形工具。管道／超级管道壁架的**墙面旋转**是独立的原版 45° 控制，旋转支架本身，包括垂直管路。原版倾斜柱子重复时也保留选定父项坐标系。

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
