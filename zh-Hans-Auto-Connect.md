[English](Auto-Connect) · [Deutsch](de-Auto-Connect) · [Español](es-Auto-Connect) · [Français](fr-Auto-Connect) · [Italiano](it-Auto-Connect) · [日本語](ja-Auto-Connect) · [한국어](ko-Auto-Connect) · [Polski](pl-Auto-Connect) · [Português (Brasil)](pt-BR-Auto-Connect) · [Русский](ru-Auto-Connect) · [Türkçe](tr-Auto-Connect) · [简体中文](zh-Hans-Auto-Connect) · [繁體中文](zh-Hant-Auto-Connect) · [Български](bg-Auto-Connect) · [Magyar](hu-Auto-Connect) · [Norsk](no-Auto-Connect) · [Українська](uk-Auto-Connect) · [Tiếng Việt](vi-Auto-Connect) · [العربية](ar-Auto-Connect) · [فارسی](fa-Auto-Connect) · [ไทย](th-Auto-Connect)

> 共用截图展示的是英文界面。

# 自动连接

连接关系明确时，自动连接会尝试为 Smart! 预览生成传送带、管道、超级管道和电线。

此功能刻意采取保守策略。如果 Smart! 无法确定连接是否有效，就会跳过该连接，以免建出混乱或损坏的布局。

## 在哪里修改连接

打开 **K → 缩放**，使用当前手持建筑对应的**自动连接**区域。对于支持的物流建筑，`U` 可打开连接设置。全局默认值位于**选项 → 模组设置 → Smart!**；当前预览的选项位于面板中。连接偏好会实时更新，不受**立即应用放置**影响。

使用面板、滚轮或数字键盘调整网格；建造前在世界中检查生成的连接和方向箭头。HUD 显示放置数值，并不提供另一个连接设置表单。默认按键及相对于玩家的控制方式请参阅[控制](zh-Hans-Controls)。

## 传送带自动连接

缩放以下建筑时可使用传送带自动连接：

- 分离器。
- 合并器。
- 传送带支架。
- 附近有输入或输出端口的机器行列。

Smart! 可预览兼容分配器之间，以及分配器与附近机器之间的传送带。

请参阅分步指南[垂直传送带辅助自动连接](zh-Hans-Lift-Assisted-Auto-Connect)。

### 分配器分支

分离器或合并器分支必须朝向其服务的机器连接口。Smart! 允许每个工厂使用一个分支，且不会向同一排机器的同一侧发送两个分支。相对的机器排可以使用相对的分支。这些规则同样适用于 Smart、可编程和优先级变体。如果所需的端口朝外，请旋转或重新定位分配器；未使用的端口朝外是正常的，本身不会产生警告。

### 垂直传送带辅助机器连接

在面板或全局传送带自动连接设置中选择**仅传送带**（默认）、**分离器处的垂直传送带**或**在建筑处使用垂直传送带**。垂直传送带选项可处理高度差，同时让平面传送带与机器接口保持齐平。使用交错和 Z 轴缩放，在一排制造站旁按不同高度和距离放置分离器或合并器。

Smart 复用现有的端口选择规则，保留流向，并收取新垂直传送带和传送带的材料。匹配的原版直接对接无需额外传送带，也不会收取对应材料。垂直传送带不能绕过解锁要求、原版附着规则或无效路线限制。

![建筑侧垂直传送带：青色的垂直传送带和传送带预览将高处的分流器连接到现有构筑站的输入口。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

建筑侧垂直传送带：青色的垂直传送带和传送带预览将高处的分流器连接到现有构筑站的输入口。

## 管道自动连接

缩放以下建筑时可使用管道自动连接：

- 管道交叉接头。
- 管道支架（地面和墙壁）。
- 液体机器。
- 液体缓冲罐。

管道端点兼容时，Smart! 可预览它们之间的管道连接。

**缩放管道支架会建成连续管路。**缩放一排管道立架或管道壁架时，Smart! 会在各副本之间铺设相连的管道，就像缩放一排传送带立架会生成连续传送带一样。液体可流经整条管路，各支架本身的吸附点仍保持空闲，方便手动连接管道。地面支架的高度和顶部角度会应用到整排，使倾斜管路保持一致。

生成的管道继承相连源管道的涂装。只有相连管道的涂装一致时，管件才会继承涂装；将预览移到没有涂装来源的连接处会恢复原来的涂装。

连接设置实时生效：修改管道等级、样式或路由会立即刷新预览。**立即应用放置**控制的是网格几何形状，而不是这些偏好。

![旋转后的管道壁架网格及其连接管道预览。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

旋转后的管道壁架网格及其连接管道预览。

### 管道接头分支

管道接头分支遵循相同的朝向和机器侧规则。T型接头和十字接头的端口在旋转时保持其实际方向。Smart! 会跳过不合适的分支，同时保留有效的连接。路径长度和传送带坡度检查使用适用的原生建造限制，而不是通用的 25 米管道或 30 度传送带限制。

## 超级管道自动连接

缩放以下建筑时可使用超级管道自动连接：

- 堆叠式超级管道立架。
- 超级管道壁架。

**缩放超级管道支架会建成连续超级管路。**缩放一排堆叠式超级管道立架时，Smart! 会在各副本之间铺设相连的超级管道，就像缩放一排传送带立架会生成传送带、缩放管道立架会生成管道一样。管路遵循该行的间距和高度，能够大幅爬升。各支架本身的吸附点保持空闲，方便手动连接超级管道。

超级管道自动连接具有独立于管道的**启用开关和路由模式**，可从 Smart 面板、建造中的自动连接设置（按住 `U`）或模组配置中设置。请参阅[设置参考](zh-Hans-Settings-Reference)。

## 旋转后的壁架管路

管道和超级管道壁架的子项完整跟随父项旋转。面板中的**墙面旋转**提供原版的 **45° 步进**，包括垂直管路。它与使一串副本弯曲的网格旋转不同。

在相对于建筑的控制方式中，Y 轴沿旋转后的墙面管路方向。在相对于玩家的控制方式中，垂直输入沿支持方向中最接近垂直的方向：对于垂直墙面管路，**X+Z + 滚轮**纵向增加管路，**Z + 滚轮**则横向增加。面板保留 X/Y/Z 列；可通过箭头查看这些轴。传送带墙面接口保留原版朝向限制，使用垂直传送带进行垂直运输。

![超级管道壁架副本保留所选角度，并显示连接路线预览。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

超级管道壁架副本保留所选角度，并显示连接路线预览。

## 电力自动连接

缩放以下建筑时可使用电力自动连接：

- 电线杆。
- 单面和双面墙壁接电桩，Mk.1–Mk.3。
- 一排用电机器。

Smart! 可将电线杆连接到附近电线杆，并根据设置和容量将机器连接到电线杆。自动模式可在水平和垂直接电桩网格间形成连续链。双面接电桩分别计算每一面的可用接口，并可从任一面为附近未连接的建筑供电。原版电线距离和随解锁变化的接口容量仍然适用。

## 缺少连接时

检查以下事项：

- 已在 Smart 面板中启用自动连接。
- 对应传送带、管道或电力等级已解锁。
- 距离合理。
- 接口朝向兼容。
- 电线杆仍有空闲连接槽。

有些布局之后仍需要手动连接。这是正常现象。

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
