[English](Controller-and-Steam-Deck) · [Deutsch](de-Controller-and-Steam-Deck) · [Español](es-Controller-and-Steam-Deck) · [Français](fr-Controller-and-Steam-Deck) · [Italiano](it-Controller-and-Steam-Deck) · [日本語](ja-Controller-and-Steam-Deck) · [한국어](ko-Controller-and-Steam-Deck) · [Polski](pl-Controller-and-Steam-Deck) · [Português (Brasil)](pt-BR-Controller-and-Steam-Deck) · [Русский](ru-Controller-and-Steam-Deck) · [Türkçe](tr-Controller-and-Steam-Deck) · [简体中文](zh-Hans-Controller-and-Steam-Deck) · [繁體中文](zh-Hant-Controller-and-Steam-Deck) · [Български](bg-Controller-and-Steam-Deck) · [Magyar](hu-Controller-and-Steam-Deck) · [Norsk](no-Controller-and-Steam-Deck) · [Українська](uk-Controller-and-Steam-Deck) · [Tiếng Việt](vi-Controller-and-Steam-Deck) · [العربية](ar-Controller-and-Steam-Deck) · [فارسی](fa-Controller-and-Steam-Deck) · [ไทย](th-Controller-and-Steam-Deck)

# 手柄與 Steam Deck（實驗性）

> ⚠️ **實驗性／社區貢獻。**Smart! 為鍵盤和滑鼠設計，沒有
> 官方手柄*按鍵綁定*；你需要通過 **Steam Input**（Steam 為各遊戲提供的
> 手柄佈局編輯器）映射按鍵。從 **34.2.0** 起，模組提供了一個面向手柄的設定：
> **點按切換變換模式**（見下文），讓 Steam Input 徑向選單可以直接控制
> Smart! 模式。歡迎在
> [Discord](https://discord.gg/SgXY4CwXYw) 的 #help 頻道反饋並分享更好的佈局。

## 為什麼不會產生衝突

Satisfactory 原版建造模式僅使用**面部按鈕、扳機、方向鍵和搖桿**。
Steam Deck 最實用的操作區域因此**完全空閒**：兩個**觸控板**、全部四個
**背鍵**（L4/L5/R4/R5）和**陀螺儀**。將所有 Smart! 綁定放在這些閒置區域，
保留原版按鈕，即可讓 Smart! 與正常建造和移動**零衝突**。

> 如果設定後原版手柄操作“失效”，幾乎總是因為
> Steam Input 中重新映射了某個*原版*按鈕，而非模組導致。讓 ABXY、扳機和方向鍵
> 保持預設，只為觸控板、背鍵和陀螺儀添加 Smart! 綁定。

## 最重要的一個綁定：Smart 面板

最實用的設定是**將一個按鈕綁定到 Smart 面板**（預設鍵 `K`）。
面板是完整的螢幕表單，可用搖桿和 `A` 操作，包含 Smart! 的**所有**
功能——各軸縮放、間距、臺階、交錯、旋轉、配方、還原及開關——
**完全不必按住按鍵**。即使不做其他設定，單這一項也能讓你用手柄使用 Smart!。

## Smart! 35 任務導航

同一個 `K` 綁定現在會打開共用的縮放／行走／升級／還原視窗。可用任務取決於手持建築。請保留指針映射，以操作任務標籤、數值控件和小幫助按鈕。需要 HUD/Camera 佈局編輯器時可綁定 `F8`。這些新增功能不會替代現有 Steam Input 佈局；手柄支持仍處於實驗階段。

## 推薦的 Steam Deck 佈局

| 操作區域 | Smart! 綁定 |
|---|---|
| **R5**（背鍵） | **Smart 面板**——鍵盤 `K`（訪問所有功能） |
| **L4**（按住） | X 軸修飾鍵——按住鍵盤 `X` |
| **L5**（按住） | Y 軸修飾鍵——按住鍵盤 `Z` |
| **L4 + L5**（同時按住） | Z 軸——同時按住 `X`+`Z` |
| **R4**（按住） | 批量拆除——按住 `Left Ctrl` |
| **右觸控板——滑動** | 模擬滑鼠滾輪 → 調整所按住的軸／目前模式（無模式時執行原版旋轉） |
| **左觸控板——徑向選單** | 數字鍵盤：`Num 8`/`Num 5`（X ±）、`Num 6`/`Num 4`（Y ±）、`Num 9`/`Num 3`（Z ±）、`Num 0`（切換軸）、`Num 1`（切換箭頭） |
| **右觸控板——按下** | “Smart 模式”徑向選單：`;` `I` `Y` `,` `U`——啟用**點按切換變換模式**後，每次選擇會保持對應模式（見下文） |
| **陀螺儀**（*可選*） | 用滑鼠瞄準進行精細建造槍定位 |

僅用背鍵和兩個觸控板，就能完成：離散縮放（左觸控板徑向選單）、連續
縮放（背鍵加右觸控板滾輪）、切換軸、切換箭頭、批量拆除，以及通過 R5 的
面板訪問所有其他功能。原版移動和建造控制保留在普通按鈕上。

## 分步設定（Steam Input）

1. 在 Steam 中選擇 Satisfactory → **⚙（控制器設定）** → **編輯佈局**。
2. 從內置的**遊戲手把**模板開始，保留原版建造控制。
3. 為建造動作集啟用**背部握把按鈕**。
4. 設定背鍵：**R5** → `K`；**L4** → `X`（按住）；**L5** → `Z`（按住）；**R4** → `Left Ctrl`
   （按住）。（同時按 L4 + L5 會自然發送 `X`+`Z`，即 Z 軸。）
5. **左觸控板** → 添加含 8 項的**徑向選單**，綁定 `Num 8`、`Num 5`、`Num 6`、`Num 4`、
   `Num 9`、`Num 3`、`Num 0`、`Num 1`。標籤設為 X+、X−、Y+、Y−、Z+、Z−、切換軸、箭頭。
6. **右觸控板** → 將**觸摸**行為設為**滑鼠滾輪**（用於即時縮放和
   數值調整）。也可將**按下**行為設為第二個模式徑向選單（見下文）。
7. *（可選）*將**陀螺儀**設為“作為滑鼠”，通過按鈕或觸控板觸摸啟用，用於精細瞄準。
8. **儲存**；也可**導出／發布**為社區佈局，供其他玩家使用。

## 手柄變換模式：點按切換

Smart! 的變換**模式**——間距（`;`）、臺階（`I`）、交錯（`Y`）、旋轉（`,`）、
配方（工廠上的 `U`）——通常**按住啟用**：滾動時需一直按住對應鍵。
Steam Input 徑向選單選擇只是瞬間*點按*，無法幫你一直按住按鍵。因此
提供了**點按切換變換模式**設定*（模組 → Smart! →
建築行為，預設關閉；於 34.2.0 加入——
[問題 #482](https://github.com/majormer/SmartFoundations/issues/482)）*。

啟用該設定後：

- **點按一次模式鍵** → 模式**開啟**並保持。滾動右觸控板
  （滑鼠滾輪）進行調整；數字鍵盤徑向選單的 `Num 0` 仍可切換該模式的軸／目標。
- **再次點按同一鍵** → 模式**關閉**，全息預覽解鎖。
- **點按其他模式鍵** → 直接**切換**模式，恰好適合“Smart 模式”
  徑向選單。一個包含 `;` `I` `Y` `,` `U` 的徑向選單即可逐次點按操作全部模式。
- HUD 會像按住按鍵時一樣顯示目前模式，讓你始終知道
  滾動將修改什麼。

以下操作始終會解除保持的模式，以免被困在某模式中：收起建造槍、
離開建造模式、切換為**不同建築**或打開任意 Smart! 面板。
放置建築後繼續使用*同一種*建築會保留模式，
如同放置期間一直按住按鍵一樣。

需要了解的幾點限制：

- `U` 僅在**工廠**上保持（配方模式）。在輸送帶分流器／輸送帶匯流器、連接器、支架和
  電線桿上，`U` 打開自動連接設定導航，仍需按住使用；如經常操作此介面，可綁定到
  可按住的背鍵（或使用包含所有這些功能的 Smart 面板）。
- 此設定**關閉**時，一切行為與以往完全相同：按住使用，以及
  快速重新點按目前按住的鍵來切換目標。（點按切換模式下，再次點按會退出
  模式；請用左觸控板徑向選單的 `Num 0` 切換目標。）
- **若感覺不對，直接關閉此設定即可**；它完全獨立，
  經典按住行為會立即還原。之後請在 #help 告訴我們遇到的情況。

**Smart 面板**（R5 → `K`）始終是無需額外設定的替代方案：所有模式和數值都在同一
表單中，無需按住或保持模式，無論此設定狀態如何都可使用。

## 初代 Steam Controller 方案

初代 Steam Controller 僅有**兩個**握把背鍵、一個搖桿和兩個觸控板（左
觸控板可按下），因此更依賴面板：

- **左握把鍵** → `X`（軸修飾鍵） • **右握把鍵** → `K`（Smart 面板）
- **左觸控板（按下徑向選單）** → 數字鍵盤數字選單（同上）
- **右觸控板** → 滑鼠滾輪（即時調整）；它本身已是“滑鼠”觸控板
- 使用**模式切換**（按住左握把鍵）提供第二個徑向選單，包含模式鍵和 `Left Ctrl`
  拆除

## 已知小問題

- **輸入提示可能閃爍**，在手柄與鍵盤／滑鼠圖標間切換：Smart! 綁定是
  Steam Input 發送的鍵盤按鍵，因此 Satisfactory 識別為“混合”輸入。僅影響外觀。
- **觸控板滾動可能跳變**（上下翻轉），取決於滑鼠滾輪設定；
  可降低滾輪靈敏度，或將觸控板設為滾輪*區域*而非
  滑動。我們正在考慮方向滑動替代方案。
- 發現其他問題？請在 #help 告訴我們，本頁會根據反饋更新。

## 致謝

本方案由社區開創，特別感謝 **BartekS**，其 `Smart! combos` Steam 佈局和
實驗形成了上述映射；也感謝 **The teacher** 推動了 Steam Deck 上的大型工廠
玩法。如果你做出了更好的佈局，請在 #help 分享。

---

_最後更新：2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0（發布草稿）_

---

<!-- localized-navigation -->

**Smart!**

[首頁](zh-Hant-Home) · [快速入門](zh-Hant-Quick-Start) · [影片與教程](zh-Hant-Videos-and-Tutorials) · [控制](zh-Hant-Controls) · [手柄與 Steam Deck](zh-Hant-Controller-and-Steam-Deck) · [Smart 面板與 HUD](zh-Hant-Smart-Panel-and-HUD) · [常見問題](zh-Hant-FAQ) · [功能圖集](zh-Hant-Feature-Gallery) · [建築圖集](zh-Hant-Buildable-Gallery)

**功能**

[Smart 輔助](zh-Hant-Smart-Assistance) · [網格縮放](zh-Hant-Grid-Scaling) · [變換](zh-Hant-Transforms) · [自動連接](zh-Hant-Auto-Connect) · [輸送梯輔助自動連接](zh-Hant-Lift-Assisted-Auto-Connect) · [輸送梯網格](zh-Hant-Conveyor-Lift-Grids) · [抽水機](zh-Hant-Water-Extractors) · [藍圖](zh-Hant-Blueprints) · [延伸](zh-Hant-Extend) · [Smart 行走](zh-Hant-Smart-Walking) · [Smart 還原](zh-Hant-Smart-Restore) · [Smart 升級](zh-Hant-Smart-Upgrade) · [Smart 拆除](zh-Hant-Smart-Dismantle) · [Smart Camera](zh-Hant-Smart-Camera) · [面向模組作者的鏡頭集成](zh-Hant-Smart-Camera-Integration)

**參考**

[術語表](zh-Hant-Glossary) · [支持的建築](zh-Hant-Supported-Buildings) · [設定參考](zh-Hant-Settings-Reference) · [相容性與多人遊戲](zh-Hant-Compatibility-and-Multiplayer) · [常見問題](zh-Hant-FAQ) · [歷史與致謝](zh-Hant-History-and-Credits) · [支持開發](zh-Hant-Support-Development) · [故障排查](zh-Hant-Troubleshooting) · [截圖清單](zh-Hant-Screenshot-Checklist)
