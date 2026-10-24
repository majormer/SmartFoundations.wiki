[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> 共用截图展示的是英文界面。

# Smart 行走

行走逐段创建相连路线。可用于传送带总线、管道、超级管道、铁轨和载具路径。它在建造前预览路线，并为新建内容收取正常材料。

![空旷平台上带转弯和抬升的三线管道行走](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## 开始新路线

1. 按类别装备**堆叠式传送带立架**、**堆叠式管道立架**或**堆叠式超级管道立架**。对于铁轨或载具路径，选择对应原版建筑。
2. 瞄准有效起始位置，然后打开 **K → 行走**。仅支持路线的建筑直接打开此任务。
3. 添加并控制区段。检查整个预览，再使用建造枪建造。

## 继续现有总线

仅手持管道或传送带不是入口。即使要从现有管道或传送带继续，也请**装备匹配的堆叠式支架**。

1. 关闭面板并装备该支架。
2. 瞄准现有线路的**开放端点**，或端点处兼容的堆叠式支架。
3. 打开 **K → 行走**，不要放置新的起始支架。
4. 检查**继续**摘要：线路数、层数和间距应描述你要继续的总线。
5. 推进新路线，建造前检查连接。

Smart 可识别规则横截面，例如四条并排线路、3×3 总线或兼容的手动网格。起始段必须水平，端点必须开放且明确。墙面／地板附着不支持。被占用端点或不规则排列不是有效继续目标。水平起始段之后的延伸可以爬升。

现有线路和支架保持原位；仅对新建内容收取材料。

## 添加线路并向后延伸

增加所继续总线的线路数或层数即可添加更多线路。例如从四线继续并增至六线：原有四线保持不变，Smart 为新增线路补上缺失的起始支架和新路线部件。扩展并不限于另外两线。

建造后，从新增线路开放的起点继续，向后延伸到来源。各线的传送流向保持不变，包括传送带朝相反方向运行的总线。请检查流向箭头；反向行走不能反转现有传送带的运输方向。

## 控制与编辑

| 控制 | 行走操作 |
|---|---|
| 前进／缩放 X | 添加区段；减少则移除最后区段 |
| 缩放 Y / Z | 支持时调整总线线路数／层数 |
| 间距 | 区段前进距离 |
| 旋转 | 转弯 |
| 台阶 | 上升或下降 |
| 交错 | 横向偏移 |

默认键见[控制](zh-Hans-Controls)。行走是**相对于区段**的；相对于玩家的缩放不会改变这些路线含义。Smart Camera 可跟随前端区段，让你留在起点。

行走标签列出各区段的**前进、转弯、抬升、偏移**与**预览出口**朝向。编辑较早区段可重新塑造其余预览。关闭**立即应用区段编辑**时，可见数值在按应用前保持暂存。等级、路由及支持的流向／样式偏好等连接选项实时生效，并单独标注。

![行走区段表、预览朝向及实时连接选项](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## 各类别规则

- 传送带保留原版流向、跨度和坡度限制。传送带无法爬升时请单独使用垂直传送带。
- 管道和超级管道遵循各自的原版路由限制。它们没有传送带式物品流向。
- 铁轨弯道使用原版风格路由，**100 m 上限适用于整条弯曲铁轨**，不只是端点间直线距离。必要时缩短转弯或拆成更多区段。独立线路保留各自车挡。
- 载具路径是有向路线。连接合适的空闲端点并使用正确行驶方向。若要用载具测试完成的路线，请提供原版所需的车站连接、燃料、电力和时刻表；仅有可见路径并不等于运输服务正在运行。

## 建造或取消

使用建造枪提交新路线。缺少材料、端点已变化或不符合原版规则的区段会阻止建造；修正预览后再试。取消或收起建造枪可丢弃未建造路线。切换任务若会丢失路线，将发出警告。

行走在本地预览，多人游戏中由权威游戏端检查建造。现有路线对象仍为普通 Satisfactory 建筑。见[兼容性与多人游戏](zh-Hans-Compatibility-and-Multiplayer)。

## 运输预览示例

![空旷平台上的铁轨行走弯道及其引入段。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

空旷平台上的铁轨行走弯道及其引入段。

![较高的侧视角区分直线载具路径区段与其弯曲延伸。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

较高的侧视角区分直线载具路径区段与其弯曲延伸。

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
