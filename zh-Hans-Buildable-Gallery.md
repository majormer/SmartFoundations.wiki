[English](Buildable-Gallery) · [Deutsch](de-Buildable-Gallery) · [Español](es-Buildable-Gallery) · [Français](fr-Buildable-Gallery) · [Italiano](it-Buildable-Gallery) · [日本語](ja-Buildable-Gallery) · [한국어](ko-Buildable-Gallery) · [Polski](pl-Buildable-Gallery) · [Português (Brasil)](pt-BR-Buildable-Gallery) · [Русский](ru-Buildable-Gallery) · [Türkçe](tr-Buildable-Gallery) · [简体中文](zh-Hans-Buildable-Gallery) · [繁體中文](zh-Hant-Buildable-Gallery) · [Български](bg-Buildable-Gallery) · [Magyar](hu-Buildable-Gallery) · [Norsk](no-Buildable-Gallery) · [Українська](uk-Buildable-Gallery) · [Tiếng Việt](vi-Buildable-Gallery) · [العربية](ar-Buildable-Gallery) · [فارسی](fa-Buildable-Gallery) · [ไทย](th-Buildable-Gallery)

> 共用截图展示的是英文界面。

# 建筑图集

这些示例着重展示放置方式或选定状态具有特殊行为的建筑。对于控制方式相同的普通工厂，无需为每种机器或等级分别展示示例。支持范围见[支持的建筑](zh-Hans-Supported-Buildings)，完整操作流程见[功能图集](zh-Hans-Feature-Gallery)。

## 垂直传送带

[垂直传送带网格](zh-Hans-Conveyor-Lift-Grids)会重复选定的原版高度和方向。

![垂直传送带在网格中保留选定的高度和方向。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-grid.png)

垂直传送带在网格中保留选定的高度和方向。

## 壁架

原版管道和超级管道壁架可按 45° 旋转。其网格 Y 轴跟随选定的父项旋转方向，包括垂直管路。面板轴保持为绝对 X/Y/Z；相对于玩家的控制会将滚轮和按键映射到这些轴。请参阅[控制](zh-Hans-Controls)和[自动连接](zh-Hans-Auto-Connect)。

![管道壁架呈 45°，连接管道沿其朝向延伸。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

管道壁架呈 45°，连接管道沿其朝向延伸。

![呈 45° 的超级管道壁架及其连接预览。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

呈 45° 的超级管道壁架及其连接预览。

## 梁、直梯与弹射板

先选择原版长度、高度或发射角度。副本会保留该选定状态。

![网格中重复所选长度的梁。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/beam-length.png)

网格中重复所选长度的梁。

![所选直梯高度重复应用，不会为每个副本重置。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/ladder-height.png)

所选直梯高度重复应用，不会为每个副本重置。

![弹射板副本保留所选发射角度；轨迹预览保持可见。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/jump-pad-angle.png)

弹射板副本保留所选发射角度；轨迹预览保持可见。

## 标志牌

两张图片均为同一 X/Z 阵列的正面视图。标志牌支架设置会改变适用的原版支架，而不改变网格。

![标志牌支架设为自动时的同一平面 X/Z 标志牌网格。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-auto.png)

标志牌支架设为自动时的同一平面 X/Z 标志牌网格。

![标志牌支架设为无时，相同网格与视角的效果。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-none.png)

标志牌支架设为无时，相同网格与视角的效果。

## 原版柱子

网格跟随所选原版柱子的坐标系。面板轴采用建筑坐标系；滚轮和按键反馈必须与其一致。通过外部方式倾斜的蓝图内容另当别论。

![原版柱子副本保留所选的复合坐标系。这并不表示其具有纵向坡度。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/native-pillar-frame.png)

原版柱子副本保留所选的复合坐标系。这并不表示其具有纵向坡度。

## 风扇、通风孔与屋顶角部

抬高视角可看清地面几何形状和重复效果。原版安装限制仍然有效。

![抬高视角后可以看清四个地面安装的大风扇。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-grid.png)

抬高视角后可以看清四个地面安装的大风扇。

![从上方查看放置控制旁的四个原版大通风孔。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-grid.png)

从上方查看放置控制旁的四个原版大通风孔。

![屋顶内角保留选定的原版形状并重复排列。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/roof-corners.png)

屋顶内角保留选定的原版形状并重复排列。

### 壁挂风扇与通风孔

先选择有效的墙面安装位置，再通过 **K → 缩放** 或滚轮/数字小键盘调整网格和间距。HUD 会显示相同的数量与间距。

![两个安装在墙上的大风扇预览，Y 方向额外增加了 1 m 间距。Smart! 保留所选的安装朝向进行重复放置。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-wall-grid.png)

两个安装在墙上的大风扇预览，Y 方向额外增加了 1 m 间距。Smart! 保留所选的安装朝向进行重复放置。

![两个壁挂大通风孔预览，同样采用 1 m 间距。原版放置限制仍然适用。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-wall-grid.png)

两个壁挂大通风孔预览，同样采用 1 m 间距。原版放置限制仍然适用。

## 地板孔

将垂直传送带地板孔放在有效的地基表面，再使用 **K → 缩放** 或常规网格操作进行重复放置。从上方检查孔洞，以便看清放置位置。此操作只重复放置地板孔，不会创建穿过孔洞的已连接垂直传送带。

![两个垂直传送带地板孔预览重复排列在地基表面。HUD 显示 2×1×1 网格；孔洞尚未建造。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/floor-hole-grid.png)

两个垂直传送带地板孔预览重复排列在地基表面。HUD 显示 2×1×1 网格；孔洞尚未建造。

## 人员电梯

Smart! 可按选定的高度和楼层停靠点配置重复新的电梯组件，无需逐个设置。之后使用游戏的正常控制延长已由 Smart 建造的井道时，它仍归属原来的 Smart 拆除组，保存和读档后也一样。

楼层停靠点属于组件的一部分，无法独立缩放。请使用原版控制延长井道。正常的放置规则、材料成本和电力要求仍适用。

![2×1×1 的人员电梯预览重复所选的 5 m 高度结构。缩放面板控制网格和间距。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/elevator-selected-height.png)

2×1×1 的人员电梯预览重复所选的 5 m 高度结构。缩放面板控制网格和间距。

## 抽水站

水平缩放、延伸与恢复功能见[抽水站](zh-Hans-Water-Extractors)。每个子项都必须通过水深和地形检查；副本保留捕获的连接几何形状。

![水平方向的两个抽水站 Smart 预览，旁边显示缩放控制，垂直重复已禁用。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

此 **2×1×1** 预览在实际水面中水平重复两个抽水站。两个目标位置均通过放置验证；**网格 Z** 和**间距 Z** 已禁用。蓝色预览尚未建造，图中没有管道汇流布局。此示例已启用电力链式连接。

![两个水平重复放置的抽水站，通过自动连接生成的短支管接入同一条主管道。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

两个水平重复放置的抽水站，通过自动连接生成的短支管接入同一条主管道。

## FICSMAS

这些类别需要正常的原版季节性配方。Smart 不会使活动全年开放。示例展示拐杖糖、圣诞花环、雪人、造雪机、巨型圣诞树和雪球炮；选定的原版形状、材料成本与放置限制仍然适用。

![季节性拐杖糖预览。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/candy-canes.png)

季节性拐杖糖预览。

![从上方查看圣诞花环预览，以便看清环形结构。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/wreath-grid.png)

从上方查看圣诞花环预览，以便看清环形结构。

![季节性雪人预览。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snowmen.png)

季节性雪人预览。

![从较高视角查看季节性造雪机预览。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-dispenser-grid.png)

从较高视角查看季节性造雪机预览。

![完整的原版季节性圣诞树。黄色是原版净空警告，并非另一种树的变体。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/giant-tree.png)

完整的原版季节性圣诞树。黄色是原版净空警告，并非另一种树的变体。

![季节性雪球炮预览。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-cannons.png)

季节性雪球炮预览。

---

_最后更新：2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0（发布草稿）_

---

<!-- localized-navigation -->

**Smart!**

[首页](zh-Hans-Home) · [快速入门](zh-Hans-Quick-Start) · [视频与教程](zh-Hans-Videos-and-Tutorials) · [控制](zh-Hans-Controls) · [手柄与 Steam Deck](zh-Hans-Controller-and-Steam-Deck) · [Smart 面板与 HUD](zh-Hans-Smart-Panel-and-HUD) · [常见问题](zh-Hans-FAQ) · [功能图集](zh-Hans-Feature-Gallery) · [建筑图集](zh-Hans-Buildable-Gallery)

**功能**

[Smart 辅助](zh-Hans-Smart-Assistance) · [网格缩放](zh-Hans-Grid-Scaling) · [变换](zh-Hans-Transforms) · [自动连接](zh-Hans-Auto-Connect) · [垂直传送带辅助自动连接](zh-Hans-Lift-Assisted-Auto-Connect) · [垂直传送带网格](zh-Hans-Conveyor-Lift-Grids) · [抽水站](zh-Hans-Water-Extractors) · [蓝图](zh-Hans-Blueprints) · [延伸](zh-Hans-Extend) · [Smart 行走](zh-Hans-Smart-Walking) · [Smart 恢复](zh-Hans-Smart-Restore) · [Smart 升级](zh-Hans-Smart-Upgrade) · [Smart 拆除](zh-Hans-Smart-Dismantle) · [Smart Camera](zh-Hans-Smart-Camera) · [面向模组作者的镜头集成](zh-Hans-Smart-Camera-Integration)

**参考**

[术语表](zh-Hans-Glossary) · [支持的建筑](zh-Hans-Supported-Buildings) · [设置参考](zh-Hans-Settings-Reference) · [兼容性与多人游戏](zh-Hans-Compatibility-and-Multiplayer) · [常见问题](zh-Hans-FAQ) · [历史与致谢](zh-Hans-History-and-Credits) · [支持开发](zh-Hans-Support-Development) · [故障排查](zh-Hans-Troubleshooting) · [截图清单](zh-Hans-Screenshot-Checklist)
