[English](Settings-Reference) · [Deutsch](de-Settings-Reference) · [Español](es-Settings-Reference) · [Français](fr-Settings-Reference) · [Italiano](it-Settings-Reference) · [日本語](ja-Settings-Reference) · [한국어](ko-Settings-Reference) · [Polski](pl-Settings-Reference) · [Português (Brasil)](pt-BR-Settings-Reference) · [Русский](ru-Settings-Reference) · [Türkçe](tr-Settings-Reference) · [简体中文](zh-Hans-Settings-Reference) · [繁體中文](zh-Hant-Settings-Reference) · [Български](bg-Settings-Reference) · [Magyar](hu-Settings-Reference) · [Norsk](no-Settings-Reference) · [Українська](uk-Settings-Reference) · [Tiếng Việt](vi-Settings-Reference) · [العربية](ar-Settings-Reference) · [فارسی](fa-Settings-Reference) · [ไทย](th-Settings-Reference)

# 设置参考

本页解释 Smart! 各设置的用途。名称在不同版本间可能略有差别。

从**主菜单 → 模组 → Smart!** 查找。此处的更改会**跨存档、跨会话保留**。（按键绑定单独设置，见[控制](zh-Hans-Controls)。）

## 传送带自动连接

用这些设置控制传送带预览。

- 启用或禁用传送带自动连接。
- 包括分离器和合并器等分配器式物流设施。
- 选择主传送带等级。
- 选择机器连接传送带等级。
- 选择路由样式：默认、弧形或直线。
- 选择机器连接高度处理：**仅传送带**、**分离器处的垂直传送带**或**在建筑处使用垂直传送带**。默认为仅传送带。
- 启用堆叠式传送带支架行为。

## 管道自动连接

用这些设置控制管道预览。

- 启用或禁用管道自动连接。
- 选择主管道等级。
- 选择机器连接管道等级。
- 选择路由样式：自动、自动 2D、直线、弧形、面条或水平转垂直。
- 可用时选择管道指示器样式。

连接偏好实时生效：等级、样式和路由变更会立即刷新预览。放置应用选项独立控制网格几何形状。

## 超级管道自动连接

超级管道预览的独立开关，不受管道自动连接影响。

- **超级管道自动连接**——启用或禁用超级管道自动连接。**默认开启。**（于 33.1.0 加入。）
- 选择超级管道路由模式。

## 电力自动连接

用这些设置控制电线预览。

- 启用或禁用电力自动连接。
- 选择连接模式。
- 设置连接范围。
- 预留电线杆接口，避免 Smart! 占满所有插槽。
- **缩放时电力链式连接**——解锁升级版电源连接器后，沿 Smart X 轴缩放工厂或发电机时，直接将相邻副本连接，而非逐个连接电线杆，无需单独延伸即可匹配常见汇流布局。Smart 面板可覆盖当前建造设置，HUD 显示实际选项。遵守各接口可用容量。**默认开启。**（于 34.2.0 加入。）

## 蓝图自动连接

针对**自己的**蓝图缩放副本之间接缝的独立开关，与上述传送带和管道自动连接独立，因此关闭普通自动连接后，蓝图副本仍可互相连接。

- **蓝图接缝自动连接**——启用或禁用缩放蓝图副本间的传送带、管道、超级管道、铁轨、有向载具路径及符合条件的电力连接。**默认开启。**（于 34.2.0 加入。）

电力接缝连接还要求启用**电力自动连接**。每条电线使用匹配且仍有容量的电线杆接口；内部电线和墙壁接电桩的两个表面分别计数。

## 蓝图默认间距

在**建筑行为**下，**蓝图默认 X/Y/Z 间距（m）**决定新蓝图建造会话各轴的初始间隙。每轴默认 **1 m**，接受 **0–100 m**。零允许紧密平铺；间隙过短可能没有空间连接传送带或管道接缝。

面板间距覆盖在当前蓝图会话中持续有效，包括重复放置。选择另一蓝图或收起建造枪会以默认值开始新会话。符合条件的未连接垂直传送带末端可用共用 Z 间距和原版允许的传送带坡度对齐堆叠副本。没有这些末端时仍用默认 Z 间距。见[蓝图](zh-Hans-Blueprints)。设置实时读取，无需重新加载世界。

## 自动连接行为

- **附近物流范围**——自动连接时，分离器、合并器、管道交叉接头和管道地板孔寻找工厂端口的距离。降低可防止自动连接伸入相邻工厂组。**默认 25 m**（先前的固定行为）。（于 34.2.0 加入。）

## 延伸

- 启用或禁用延伸。
- 支持时启用或禁用延伸中的电力复制。
- 沿线路在建筑间链式连接电力（解锁升级版电源连接器后）。
- 从没有电线杆的来源开始新汇流布局时链式连接电力。

## 缩放

- 网格改变时自动锁定会在修改网格后锁住全息预览，防止大型预览意外移动。**默认开启**（自 32.1.2 起）；若希望预览保持自由定位，可在此关闭。原版锁定键可解除单次锁定。
- **相对于玩家的控制**——使建造跟随视线而非固定方位轴：鼠标滚轮朝你面对的方向扩展，数字键盘成为方位控制（远离／靠近、右／左、上／下）。适用于缩放、间距、台阶、交错和旋转。**默认关闭**；开启前经典控制不变，Smart 面板始终保留固定 X/Y/Z。完整说明见[控制](zh-Hans-Controls)。（于 34.1.0 加入。）
- **点按切换变换模式**——点按变换键（间距、台阶、交错、旋转或工厂配方）开启模式，再次点按关闭，点按另一键切换模式。面向手柄、Steam Deck 和无障碍配置：Steam Input 径向／触摸菜单只能快速点按，无法保持按键。收起建造枪、切换建筑或打开面板总会释放模式。**默认关闭**；开启前经典按住行为不变，关闭即刻恢复。径向菜单设置见[手柄与 Steam Deck](zh-Hans-Controller-and-Steam-Deck)。（于 34.2.0 加入。）

## 滚轮步长

位于模组设置中的**建筑行为**。指定每格鼠标滚轮对网格变换的改变量。这四种步长由网格缩放、延伸、恢复和 Smart 行走共用，因此这里的调整会改变各处滚动建造的手感。（于 33.5.3 加入。）

- **间距步长**（m）——每格增加的间距米数（也用于延伸间距和行走区段前进量）。
- **台阶步长**（m）——每格增加的高度偏移米数（也用于行走区段抬升量）。
- **交错步长**（m）——每格增加的交错米数（也用于行走区段偏移量）。
- **旋转步长**（度）——每格增加的旋转角度（也用于行走区段转弯）。

默认为 0.5 m 和 5°。距离步长接受 0.1–8 m；旋转接受 0.5–90°。

## Smart 面板

- **立即应用放置**控制网格／变换几何形状。关闭时，应用才会更新预览；关闭面板丢弃未应用的放置修改。
- **立即应用区段编辑**是对应的行走几何控制。
- 连接偏好、配方和适用的原版建筑控制仍实时生效，并单独标注。
- 手动移动后的面板会跨存档记住位置；可用位置重置恢复。

## Smart 升级

- **保留拆除组**默认开启。受支持的替换保留原有组；关闭后跳过 Smart 的归属转移，不会剥离原版成员关系。

## HUD

- 显示或隐藏 HUD。
- 更改 HUD 缩放。
- 更改 HUD 位置。
- 选择六种 HUD 主题之一。
- 进入**继续游戏后编辑 HUD 布局**，随后移动／调整大小、预览、保存或取消。
- **重置 HUD 外观**恢复默认。HUD 外观和面板位置在本地适用于所有存档；Camera 范围不影响它们。

## Smart Camera 2.0 范围

在**模组 → Smart! Camera** 中，视图自动显示在提供它们的模组和镜头名称下，包括未激活的视图。内置建造枪视图有独立启用控制。各视图位置采用 0–1 归一化坐标，每轴分辨率为 64–2048 像素，缩放为 0.1–2，采集频率为每秒 5–60 次，亮度为 −3 至 +3 EV。适用的建造镜头距离为 5–50 m。镜头设置立即生效；被菜单隐藏的视图在继续游戏时更新。**所有存档**只更新该镜头全局和现有已存配置中的所编辑字段，包括当前世界。**此存档**只修改当前原版存档配置。无关字段和其他镜头保持不变。

在所有存档中选择**使用模组建议**会跨存档重置该镜头。在此存档中选择**使用全局设置**只移除当前覆盖。取景／距离重置仅修改这两个字段。布局编辑会预览到共用的**完成／锁定**；取消会丢弃未提交布局／HUD 更改。见 [Smart Camera](zh-Hans-Smart-Camera)。

## 箭头

- 显示或隐藏方向箭头。
- 启用环绕动画。
- 显示或隐藏 X/Y/Z 标签。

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
