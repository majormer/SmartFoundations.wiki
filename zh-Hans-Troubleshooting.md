[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# 故障排查

来自 Discord 和发布历史的更多常见问题见[常见问题](zh-Hans-FAQ)。

## Smart! 控制没有反应

检查以下事项：

- 正在手持建造枪。
- 有活动的建筑全息预览。
- Smart! 控制仍绑定在选项 > 按键绑定 > “Smart! 模组控制”下。
- 未在搜索框或其他界面中输入。
- Smart! 模组已启用。

默认面板键：`K`。

## 鼠标滚轮旋转而不是缩放

没有活动 Smart 模式时，这是正常现象。除非按住 Smart 修饰键或模式键，否则 Smart! 会把鼠标滚轮留给原版旋转。

用鼠标滚轮缩放：

- 按住 `X` 调整 X。
- 按住 `Z` 调整 Y。
- 按住 `X + Z` 调整 Z。

用鼠标滚轮调整变换：

- 按住 `;` 调整间距。
- 按住 `I` 调整台阶。
- 按住 `Y` 调整交错。
- 按住 `,` 调整旋转。

## 自动连接跳过了某些内容

无法安全建立连接时，自动连接会将其跳过。

发生时，Smart! HUD 会在瞄准期间显示简短摘要，例如*“跳过 2 条传送带连接：坡度过大”*，让你知道哪些没有连接及其原因。有些自动连接流程只省略无效连接；要求完整验证路线的流程可能阻止整个放置操作。请阅读当前预览信息和报价。

传送带和管道可在游戏本身允许手动放置的任何位置连接，因此现在只有确实无法布线时才会出现“坡度过大”或“形状无效”，而不会仅因接口角度难处理就出现。若连接被跳过，通常手动建造同一条传送带或管道也无法完成。

常见原因：

- 自动连接已禁用。
- 等级设置不正确。
- 接口**太远**。
- 传送带**坡度过大**，无法建造（游戏本身也会拒绝）。
- 传送带形状**无效**（规划的曲线无法建造）。
- 接口方向不兼容。
- 分配器之间的一条**线路**无法完成。
- 电线杆没有空闲连接槽。

若因坡度过大或距离过远跳过连接，稍微将网格移离建筑，或减小层间高度偏移，通常可使其进入有效范围。尝试放置更小测试布局，确认预览卡在哪一部分。

## 延伸不启动

检查以下事项：

- 延伸已启用。
- 正在瞄准现有来源建筑。
- 手持匹配的建筑。
- Smart! 尝试延伸的方向有空间。
- 未双击 `Num 0` 在本次会话中禁用 Smart 自动连接和延伸。

## Smart 升级似乎卡住或有风险

大型传送带和垂直传送带升级完成后，请稍等片刻。传送网络可能需要时间稳定。

若超大规模升级后诊断仍显示异常，请先保存并重新加载，再尝试更多修复操作。

## 手持管道或传送带时无法使用行走

关闭面板，装备匹配的**堆叠式支架**，瞄准现有开放端点，再打开 **K → 行走**。检查继续摘要。不要先放新的起始支架。墙面／地板附着点，以及不明确或已占用端点，不能用于继续总线。见 [Smart 行走](zh-Hans-Smart-Walking)。

## Camera 启用状态或布局似乎没有变化

原版菜单会隐藏镜头画面。修改启用状态后请继续游戏。Camera 2.0 中显式的**所有存档**编辑包含当前世界的已保存覆盖；局部例外请选择**此存档**。菜单设置立即保存，而拖动的布局／HUD 更改需要**完成／锁定**。共用取消操作会丢弃待提交布局编辑。这些设置无需重新加载世界。

## 报告问题

报告问题时请包含：

- 尝试建造的内容。
- 建筑名称。
- 网格大小。
- 当时启用的 Smart 功能。
- 是否涉及自动连接或延伸。
- 单人或多人游戏。
- 多人时是主机还是客户端。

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
