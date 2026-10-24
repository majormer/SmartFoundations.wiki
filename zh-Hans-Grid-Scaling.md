[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> 共用截图展示的是英文界面。

# 网格缩放

网格缩放是 Smart! 的主要功能，可将一个建造枪预览变成多个建筑。

适用于：

- 大面积地基平台。
- 成排机器。
- 存储墙。
- 重复的墙壁、坡道、围栏等简单建筑。

![网格数量及其对应的地基预览](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## 使用方法

1. 装备一种建筑。
2. 瞄准第一个建筑的放置位置。
3. 增加 X、Y 或 Z，直到预览符合所需布局。
4. 点击一次即可建造整个网格。

Smart! 会在确认前显示完整预览。每个复制的建筑都需要材料。

## 面板、滚轮与键盘控制

- **面板：**打开 **K → 缩放**，输入 X/Y/Z **网格**数量，并使用各轴方向按钮。若关闭即时放置编辑，请按**应用**。
- **鼠标滚轮：**按住 `X` 调整 X、`Z` 调整 Y，或 `X + Z` 调整 Z，然后滚动。
- **数字键盘：**`8/5` 调整 X、`6/4` 调整 Y、`9/3` 调整 Z。

运行时 HUD 显示网格和当前调整项。相对于玩家会改变世界内控制选择方向的方式；面板保留网格 X/Y/Z。参阅[控制](zh-Hans-Controls)和[变换](zh-Hans-Transforms)。

## 理解 X、Y 与 Z

| 轴 | 通俗解释 |
|------|-------------------|
| X | 相对于起始建筑的前／后 |
| Y | 相对于起始建筑的左／右 |
| Z | 向上／向下的层 |

具体方向跟随建筑旋转。旋转全息预览时，网格也随之旋转。

## 负方向

使用面板各轴的 +/− 方向按钮，或相应方向控制，向反方向扩展网格。当起点在布局远端，而你想让网格向自己延伸时十分有用。

完整的垂直传送带放置流程见[垂直传送带网格](zh-Hans-Conveyor-Lift-Grids)。

## 选定形状与特殊轴

选择首端、高度和顶部方向后，即可重复 Mk.1–Mk.6 垂直传送带。副本保留形状和流向；每个副本都需要自己的有效原版附着点。原版柱子按其有效倾斜角复制和设置间距。管道和超级管道壁架跟随选定父项旋转，包括垂直管路。箭头和相对于玩家的控制使用相同坐标系；面板保留 X/Y/Z 字段。

梁保留所选长度和模式，直梯保留原版节段间距，弹射板保留所选发射角。标志牌网格提供**自动／无**支架；可用普通微调定位。原版安装与放置许可仍然适用。

## 大型网格

Smart! 为大规模缩放设计。大型预览在支持时采用更轻量的表示；扩展网格时只添加新增部分，已有内容保持原位，不必重绘整个预览。直接跳至超大网格时，会在片刻内逐步填充，而非一次显示全部导致卡死。（超大型网格仍受游戏引擎同时承载能力限制；接近限制时 Smart! 会警告。若单击放置的数据量过大，Smart! 现在会显示“放置规模过大”并拒绝，而非静默失败。预览会保留，只需缩小一两步、放置，再从那里继续。）

## 支持的建筑

Smart! 最适合大小已知、放置行为正常的标准建筑。某些特殊 Satisfactory 全息预览更复杂，可能需要专门的 Smart! 支持。

杆架类建筑也可缩放，包括传送带立架、管道立架和管道壁架；Smart! 会将其高度（以及管道支架顶部角度）应用到整排。缩放一排支架时，Smart! 还可建造其间的传送带或管道；见[自动连接](zh-Hans-Auto-Connect)。

Mk.1–Mk.3 单面和双面墙壁接电桩支持网格缩放，默认间隔为 1 m。其电力预览遵守每一面接口的连接容量。

如果某建筑缩放不正确，请先缩小规模测试，并在问题报告中注明建筑名称。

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
