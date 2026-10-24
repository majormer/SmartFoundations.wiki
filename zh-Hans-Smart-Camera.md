[English](Smart-Camera) · [Deutsch](de-Smart-Camera) · [Español](es-Smart-Camera) · [Français](fr-Smart-Camera) · [Italiano](it-Smart-Camera) · [日本語](ja-Smart-Camera) · [한국어](ko-Smart-Camera) · [Polski](pl-Smart-Camera) · [Português (Brasil)](pt-BR-Smart-Camera) · [Русский](ru-Smart-Camera) · [Türkçe](tr-Smart-Camera) · [简体中文](zh-Hans-Smart-Camera) · [繁體中文](zh-Hant-Smart-Camera) · [Български](bg-Smart-Camera) · [Magyar](hu-Smart-Camera) · [Norsk](no-Smart-Camera) · [Українська](uk-Smart-Camera) · [Tiếng Việt](vi-Smart-Camera) · [العربية](ar-Smart-Camera) · [فارسی](fa-Smart-Camera) · [ไทย](th-Smart-Camera)

> 共用截图展示的是英文界面。

# Smart Camera 2.0 玩家指南

> **未发布草稿。**为协调发布的 Smart! 35.0.0 准备。此候选版本不兼容 SMR 上的当前 Smart! 包。Smart Camera 可单独运行；协调的 Smart! 版本为 35.0.0。

Smart Camera 在建造时提供额外视图。没有 Smart! 时跟随普通全息预览；兼容 Smart! 启用时接受 Smart 的网格／前沿取景，也允许其他模组提供独立镜头视图。它不会改变放置许可、资源成本或世界中的建筑数据。

## 开始使用

1. 加载游戏并用建造枪选择普通建筑。内置视图会跟随该全息预览；垂直传送带使用端点视图。
2. 安装并启用兼容 Smart! 后，Smart 提供其 build-preview 视图。等效的默认／Smart 视图不会重复出现。
3. 打开**模组 → Smart! Camera**配置内置视图和已注册镜头。其他模组在加载的世界中注册后，其易读名称／镜头会自动出现；无需输入 ID 或手动配置。
4. 若只想使用其他模组提供的镜头，请禁用**内置建造枪视图**。已注册视图有各自的启用控制。

### 关闭 Smart! 辅助时的内置视图

![关闭 Smart! 建造辅助后，Smart Camera 的内置视图仍跟随单个大风扇全息图。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-built-in.png)

关闭 Smart! 建造辅助后，Smart Camera 的内置视图仍跟随单个大风扇全息图。

本例安装了 Smart!，但关闭了当前会话的辅助功能。画中画由 Smart Camera 本身提供，而非 Smart! 的网格摄像机。关闭辅助后，请重新选择建筑。

## 控制

| 默认控制 | 操作 |
|---|---|
| `[` | 切换当前建造镜头角度，包括关闭 |
| 按住 `]` + 鼠标滚轮 | 调整建造镜头距离；向上滚动拉近，向下滚动拉远 |
| `F8` | 进入实时布局编辑模式 |
| 拖动视口标题栏 | 移动该已注册视口 |
| 拖动任意 L 形角点 | 调整该已注册视口大小 |
| **完成／锁定** | 保存待提交布局更改并返回建造 |

可在原版**选项 → 按键绑定 → Smart! Camera 控制**区域重新绑定三项 Camera 操作。它们不需要数字键盘。编辑模式之外，视口不拦截普通建造点击。提供绝对镜头位姿的模组负责自己的瞄准控制；Camera 的建造角度／缩放键不会替代它们。

## 角度与垂直传送带

建造模式包括**左前 45°、前方 45°、右前 45°、后方 45°、俯视、前方水平**以及仅垂直传送带可用的**潜望镜**；**关闭**隐藏建造视图。潜望镜从选定的垂直传送带端点向外看，便于设置高度时检查方向与对齐。普通非垂直传送带预览切换时会跳过此模式。建造镜头距离可调范围为 5–50 m。

显式角度覆盖可替代自动垂直传送带取景。若要恢复自动行为且不丢失布局，请在所有存档角度菜单选择**使用模组取景和距离**，或对此存档选择**使用全局取景和距离**。只更改布局会保留继承的取景和距离。

## 移动与缩放视图

视图可见时按 **F8**。每个活动视口会显示模组／镜头标题及四个角点手柄。拖到有助于建造的位置，松开完成预览操作。镜头在世界中的位置、全息预览的原版放置，与覆盖层的屏幕矩形相互独立。

![实时布局标题栏与缩放手柄](https://raw.githubusercontent.com/majormer/SmartCamera/master/docs/images/2.0/edit-mode.png)

编辑器使用上次选择的**所有存档／此存档**范围，初始为所有存档。可在编辑器内选择范围，或在 Camera 设置中选择范围后再进入**继续游戏后编辑视口布局**。更改编辑器范围会保留当前预览。显式的所有存档编辑包含此存档及该镜头已有的其他存档配置。选中所有存档时移动或缩放，会更新这些配置的位置和大小。亮度、启用等其他设置保留各自数值。选择此存档则只修改当前世界布局。按**完成／锁定**保存全部待提交编辑，或按**取消**／Escape 丢弃。安装 Smart! 时，相同的完成／锁定和取消也会完成其 HUD 外观预览；HUD 偏好仍跨存档生效。再次按 F8 会保存并退出。未激活视图保留在设置中，但必须有活动主体才会显示在实时布局编辑器中。

## 设置与持久保存

已注册镜头显示**启用**、**活动／未活动**、屏幕 X/Y、宽度／高度、缩放、更新频率和亮度。适用的建造视图还显示角度和距离。数值实时应用并立即保存；无需重新加载世界。

| 设置 | 含义与范围 |
|---|---|
| 位置 X / Y | 从左上角起算的归一化屏幕位置，0–1 |
| 宽度／高度 | 渲染目标尺寸，每轴 64–2048 像素 |
| 缩放 | 显示缩放 0.1–2；实际屏幕大小为尺寸 × 缩放 |
| 更新频率 | 每秒采集 5–60 次；默认建议为 20 |
| 亮度 | −3 至 +3 EV；正值提亮画面。如画面泛白请降低。 |
| 建造视图距离 | 使用方采用建造角度时为 500–5000 cm（5–50 m） |

先使用提供方建议，再只调整必要项。更高的分辨率、更新频率和更多活动视图会增加渲染开销。

**所有存档**将编辑的字段应用到全局以及该镜头已有的存档覆盖。例如，即便之前为当前世界保存了布局，在所有存档下禁用镜头也会在当前世界禁用。更改亮度不会覆盖保存的窗口位置，更改位置也不会重新启用已禁用镜头。**此存档**只编辑当前原版存档配置；其他存档与全局数值不变。后续编辑使用明确选择的范围。偏好属于本地安装／玩家，并非同步给服务器所有人的设置。存档名称不是身份键，不要通过重命名文件管理 Camera 配置。

在所有存档下选择**使用模组建议**会重置该镜头在全部存档中的完整配置，包括已保存覆盖。在此存档下选择**使用全局设置**仅移除此存档的覆盖。其他镜头不变。取景／距离继承选项只重置这两个控制，并保留布局。旧数字配置在调整或重置前保留其显式设置。

## 多模组

每个模组可用稳定的命名空间字符串 ID 注册多个镜头。即使视图未激活，易读模组名和镜头名也保持可见。缺少主体、禁用视图或打开原版菜单可能使其不活动，但不会移除设置条目。

附带的**太空电梯镜头**参考使用 `SpaceElevatorCamera:player-look`。其原点保持在原版太空电梯上方；玩家转向会让视图旋转 360°，上下看会改变俯仰。玩家移动不会平移它。没有电梯就不会渲染参考视图。这是独立的使用方示例，并非 Camera 内置行为，也不依赖 Smart!。

![布局编辑器显示两个独立视图：Smart! 建造预览和 Space Elevator Camera。标题栏与角落的调整手柄标明了正在编辑的视图。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-multiple-views.png)

布局编辑器显示两个独立视图：Smart! 建造预览和 Space Elevator Camera。标题栏与角落的调整手柄标明了正在编辑的视图。

小型建造视图将两个风扇预览保持在画面内，而独立的太空电梯视图俯瞰世界的另一处。在编辑模式中分别移动和调整各窗口大小；点击**完成 / 锁定**保存所选布局。

## 菜单、多人游戏与故障排查

原版暂停／交互菜单会隐藏画面并暂停采集。继续游戏后恢复符合条件的视图。编辑模式是特意保留的例外，便于调整实时矩形。

渲染在每个本地客户端进行，包括单机和多人客户端；专用服务器不渲染这些视图。按模组管理器要求使用匹配的已发布包。不安装 Camera 或 Smart!，普通存档仍可使用。

若没有视图，检查加载世界的注册列表、启用状态、内置开关、活动主体及角度（关闭会隐藏建造视图）。若垂直传送带取景与预期不同，恢复取景／距离继承。若使用方镜头消失，该模组可能已没有有效主体。特定硬件启动黑屏和旧的最新建筑报告仍分别跟踪；本指南不承诺已解决所有已报告的图形／网络问题。

开发者请参阅[使用方 API 指南](zh-Hans-Smart-Camera-Integration)和[完整参考插件](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera)。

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
