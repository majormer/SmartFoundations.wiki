[English](Controls) · [Deutsch](de-Controls) · [Español](es-Controls) · [Français](fr-Controls) · [Italiano](it-Controls) · [日本語](ja-Controls) · [한국어](ko-Controls) · [Polski](pl-Controls) · [Português (Brasil)](pt-BR-Controls) · [Русский](ru-Controls) · [Türkçe](tr-Controls) · [简体中文](zh-Hans-Controls) · [繁體中文](zh-Hant-Controls) · [Български](bg-Controls) · [Magyar](hu-Controls) · [Norsk](no-Controls) · [Українська](uk-Controls) · [Tiếng Việt](vi-Controls) · [العربية](ar-Controls) · [فارسی](fa-Controls) · [ไทย](th-Controls)

> 共用截图展示的是英文界面。

# 控制

Smart! 控制位于**选项 > 按键绑定 > “Smart! 模组控制”**，可自行重新绑定。（Smart! Camera 的按键位于旁边的 **“Smart! Camera 控制”**区域。）

## 选择控制方式

| 功能 | Smart 面板 | 世界内控制与反馈 |
|---|---|---|
| 网格与变换 | **K → 缩放**：直接设置数量、间距、台阶、交错和旋转 | 修饰键 + 滚轮或数字键盘；HUD 显示当前目标与数值 |
| 自动连接 | 对应连接区域；`U` 可在支持的建筑上打开连接设置 | 生成的路线和流向箭头显示在预览中；正常使用建造枪即可建造 |
| 延伸 | **K → 延伸 → 选择来源**；来源摘要、方向和放置控制 | 悬停匹配来源仍是快捷方式；不加修饰键的滚轮切换方向；缩放控制重复模块 |
| 行走 | **K → 行走**：区段、路线和连接控制 | 用文档所述行走控制转向；HUD 显示当前区段与路线 |
| 升级 | **K → 升级**：半径／网络、目标、扫描、等级和材料检查 | 网络的**选择目标**临时接受一次世界点击；HUD 并非升级表单 |
| 恢复 | **K → 恢复**：网格预设与模块 | 加载后用缩放控制调整预览；`U` + `Num 9/3` 切换最近恢复项 |
| HUD/Camera 布局 | `F8` 打开布局编辑 | 解锁时拖动／缩放；**完成／锁定**后提交；Camera 模式／缩放也有独立按键 |

只提供适用于手持建筑的控制。HUD 是实时反馈，并非另一个直接输入面板。以下默认键均可重新绑定；操作流程和限制见各功能页。

![缩放面板支持在世界预览旁直接输入放置数值。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

面板支持直接输入数值；滚轮和键盘也能调整同一放置操作，HUD 会提供反馈。

## 默认按键

| 按键 | 作用 |
|-----|--------------|
| `K` | 打开或关闭共用的缩放 / 延伸 / 行走 / 升级 / 恢复窗口 |
| `F8` | 编辑 HUD 布局；安装 Smart Camera 后可同时编辑 HUD 和镜头布局 |
| `Num Decimal` | 切换本次会话的 Smart 建造辅助 |
| `Num 8` | 增大当前数值 |
| `Num 5` | 减小当前数值 |
| `Num 6` | 增加 Y 网格数量 |
| `Num 4` | 减少 Y 网格数量 |
| `Num 9` | 增加 Z 网格数量 |
| `Num 3` | 减少 Z 网格数量 |
| `X` | 按住后用共用控制或鼠标滚轮调整 X |
| `Z` | 按住后用共用控制或鼠标滚轮调整 Y |
| `X + Z` | 同时按住后用共用控制或鼠标滚轮调整 Z |
| `;` | 按住进入间距模式 |
| `I` | 按住进入台阶模式 |
| `Y` | 按住进入交错模式 |
| `,` | 按住进入旋转模式 |
| `Num 0` | 切换当前模式的轴 |
| `U` | 在生产建筑上选择配方；在适用建筑上设置连接或标志牌支架 |
| `Num 1` | 切换方向箭头 |
| `Mouse Wheel` | 调整当前 Smart 模式；没有 Smart 模式时执行原版旋转 |

## 临时禁用 Smart

按 **Num Decimal** 切换本次会话的 Smart 建造辅助。禁用时会取消当前 Smart 预览。重新选择配方即可正常放置，包括超出 Smart 放置大小限制的原版蓝图。再次按同一键可重新启用辅助。

已保存的模组设置保持不变。此选择在切换配方和收起建造枪后保留，多人游戏中的每位玩家分别控制自己的辅助。如果键盘没有数字键盘，可在选项中重新绑定**切换 Smart（会话）**。它与下述双击 Num 0 快捷方式不同。

完整流程见 [Smart 辅助](zh-Hans-Smart-Assistance)。

## 基本缩放

仅缩放网格时：

- `Num 8` / `Num 5` 修改 X。
- `Num 6` / `Num 4` 修改 Y。
- `Num 9` / `Num 3` 修改 Z。

使用鼠标滚轮缩放时，按住 `X`、`Z` 或同时按住两者。

## 模式键

按住某些键可临时改变增加／减少控制的作用。

| 按住 | 模式 | 用途 |
|------|------|------------|
| `;` | 间距 | 增减间隙 |
| `I` | 台阶 | 逐行或逐列抬高 |
| `Y` | 交错 | 偏移行或层 |
| `,` | 旋转 | 形成水平弧线 |
| `U` | 配方 | 选择或清除配方 |

按住其中一个模式键时，用 `Num 8`、`Num 5` 或鼠标滚轮调整数值。按 `Num 0`，或快速**重新点按当前按住的模式键**，可切换此模式编辑的轴，无需伸手按数字键盘。

## 交错：堆叠与平面

交错有四种模式，分为两类：

- **堆叠**——随高度上升而倾斜的垂直堆叠。
- **平面**——沿长度逐渐横向偏移的一行。

`Num 0` 在堆叠和平面间切换，重新点按交错键（`Y`）切换同类内的方向，`Num 9` / `Num 3` 可直接跳至堆叠或平面。

## 相对于玩家的控制（可选）

在模组设置（建筑行为）中开启**相对于玩家的控制**后，建造会跟随你的视线方向，而不是固定的方位轴：

- **鼠标滚轮**朝你面对的方向扩展建造。
- 数字键盘变为**方位控制**：`Num 8` / `Num 5` 远离／朝向你，`Num 6` / `Num 4` 向右／向左，`Num 9` / `Num 3` 向上／向下。
- 按住变换模式时，HUD 显示滚轮驱动的方向：**前后**、**横向**或**垂直**；快速重新点按模式键可在它们之间切换。

默认关闭，因此启用之前经典控制不会变化。Smart 面板始终使用固定的 X/Y/Z。

## 旋转支架与路线控制

启用相对于玩家后，对于垂直的管道／超级管道墙面管路，**X+Z + 滚轮**执行垂直缩放，**Z + 滚轮**执行横向缩放。面板继续提供建筑 X/Y/Z；箭头显示旋转后的方向。原版柱子的控制同样跟随其有效的倾斜坐标系。

行走使用相对于区段的前进、线路、层级、转弯、抬升和偏移控制。相对于玩家不会重新映射这些路线含义。要开始或继续管线总线，请手持**匹配的堆叠式支架**，而非管道／传送带配方本身。见 [Smart 行走](zh-Hans-Smart-Walking)。

镜头默认键：`[` 切换建造镜头角度，`]` + 滚轮调整距离，**F8** 进入／退出布局编辑。每项操作都可重新绑定。编辑模式之外，覆盖层不会拦截放置点击。提供绝对世界位姿的镜头采用来源模组的瞄准控制，而非建造镜头角度键。

## 重复最近的恢复项

按住 `U` 并按 `Num 9` 可浏览本次会话应用过的 Smart 恢复预设（最新优先），按 `Num 3` 可返回。每项都会像在 Smart 面板中按**应用**一样进入待放置状态，所以反复放置同一恢复项只需瞄准、点击、`U` + `Num 9`、再次瞄准、点击。

## 双击 Num 0

未按住模式键时，双击 `Num 0` 可切换当前会话的 Smart 自动连接与延伸功能。当 Smart! 试图辅助而你只想进行一次正常放置时，这很有用。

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
