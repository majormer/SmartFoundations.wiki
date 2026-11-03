[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> 共用截图展示的是英文界面。

# Smart! 蓝图

在 Smart 网格中重复已保存的蓝图，并连接相邻副本之间的兼容端点。每个副本仍是独立的原版蓝图；Smart 按正常建造成本添加副本之间的连接。

## 设计所需的连接

在希望连接的边缘保留**开放末端**：传送带、管道、超级管道、铁轨末端，或有方向的载具路径端点。机器或分配器端口本身并不意味着要连接附近所有匹配端口。请保留明确且兼容的端点，并检查预览。

1. 在原版蓝图设计器中保存可重复的模块。
2. 在建造枪中选择该蓝图。
3. 扩大网格并调整间距。
4. 检查接缝预览和材料总成本，然后建造。

## 支持的接缝

| 类别 | 检查事项 |
|---|---|
| 传送带 | 兼容的开放末端与物品流向；原版跨度、弯曲和坡度限制 |
| 管道 | 匹配的开放端点；原版路由与长度限制 |
| 超级管道 | 兼容的开放端点；连续路线和已供电的入口 |
| 铁轨 | 空闲的匹配端点；符合原版规则的弯曲，整条样条长度不超过 100 m |
| 载具路径 | 兼容的有向空闲端点；保留行驶方向和原版路径有效性 |
| 电力 | 匹配、符合条件且有容量的接口；同时启用电力自动连接 |

连接可跨越相邻行和列。垂直管道或超级管道端点可连接兼容的堆叠副本。现有内部连接会保留；端点被占用、关系不明确或无效时，不会据此凭空生成路线。

## 使用垂直传送带末端堆叠蓝图

没有符合条件的开放垂直传送带末端时，堆叠副本使用配置的默认 **Z 间距**。

存在垂直传送带末端时，Smart 会寻找尚未连接、朝向相反且传送流向兼容的垂直传送带端点，并尝试用**整个网格共用的一个 Z 间距**对齐堆叠副本。若原版传送带规则允许，连接的传送带可稍有坡度；端点不必处于完全水平的直线上。

这不是为每条线路单独设定 Z 偏移，也不会连接每个机器端口。有冲突或不明确的末端不能定义多个不同的层高。请检查选定的间距与接缝预览，不要假定所有末端都能连接。垂直传送带放置、传送带坡度、长度、解锁和材料仍受原版规则限制。

## 间距与设置

在**建筑行为**下分别设置**蓝图默认 X/Y/Z 间距（m）**。默认为 1 m；设为 0 可紧密平铺。面板中的当前间距覆盖值在本次蓝图会话中有效；切换蓝图或收起建造枪会恢复配置的默认值。如上所述，垂直传送带末端对齐可为符合条件的堆叠布局确定共用的 Z 间距。

**蓝图接缝自动连接**独立于普通的附近传送带/管道自动连接。电力接缝还要求启用**电力自动连接**。内部电线占用接口容量，每个墙壁接电桩表面有各自的接口。原本独立的内部电路保持独立。

## 归属、限制与多人游戏

每个副本都可独立拆除。在原版设计器内部，允许的 Smart 建造内容归该设计器所有；Smart 不会允许放置设计器拒绝的建筑。

“建筑行为”下的 **蓝图放置安全限制** 默认启用。对于远程多人游戏客户端，它会阻止预估超过 2,000 个建筑的蓝图网格，计算包括原始建筑和所有副本。您可以实时禁用此设置以尝试更大的放置，但这会增加冻结、断开连接和失败的风险。正常的材料、放置和建造载荷检查仍然适用。如果放置被拒绝，请分小块建造。

多人游戏采用服务器权威验证，并按正常成本建造。端点变化或资源不足可能使原先有效的预览失效。请参阅[自动连接](zh-Hans-Auto-Connect)和[兼容性与多人游戏](zh-Hans-Compatibility-and-Multiplayer)。

## 垂直传送带末端堆叠示例


![两个工厂蓝图楼层，每层均有一台构筑站和外置垂直传送带。Smart! 将下层输出垂直传送带连接到上层输入垂直传送带。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

两个工厂蓝图楼层，每层均有一台构筑站和外置垂直传送带。Smart! 将下层输出垂直传送带连接到上层输入垂直传送带。

将垂直传送带放在工厂楼板外侧，避免井道和外壳与重复放置的建筑重叠。在楼层边界处保留兼容且未连接的输入端和输出端。Smart! 可据此选择统一的楼层间距并连接各副本。此图仅展示连接布局；仍需配置生产配方和供电。

## 铁轨与载具路径的衔接

![前景中，Smart! 用中间的一段轨道连接两个铁轨蓝图模块。两侧外端和两处连接点均清晰可见。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

前景中，Smart! 用中间的一段轨道连接两个铁轨蓝图模块。两侧外端和两处连接点均清晰可见。

在每个预定边界保留一个未连接的铁轨端点。连接轨道必须满足原版的曲率和长度限制。仅在视觉上对齐还不够，请确认预览确实连接了两端。

![带方向的载具路径路段连接相邻的蓝图副本。箭头清楚地显示两条平行车道的行驶方向相反。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

带方向的载具路径路段连接相邻的蓝图副本。箭头清楚地显示两条平行车道的行驶方向相反。

装备载具路径即可查看方向箭头。将出发端连接到兼容的到达端；仅仅靠近并不能形成有方向的路线。这里的颜色是建造工具对现有路段的显示，并非新建的行走路线。此近景重点展示副本间的连接。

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
