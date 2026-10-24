[English](Controls) · [Deutsch](de-Controls) · [Español](es-Controls) · [Français](fr-Controls) · [Italiano](it-Controls) · [日本語](ja-Controls) · [한국어](ko-Controls) · [Polski](pl-Controls) · [Português (Brasil)](pt-BR-Controls) · [Русский](ru-Controls) · [Türkçe](tr-Controls) · [简体中文](zh-Hans-Controls) · [繁體中文](zh-Hant-Controls) · [Български](bg-Controls) · [Magyar](hu-Controls) · [Norsk](no-Controls) · [Українська](uk-Controls) · [Tiếng Việt](vi-Controls) · [العربية](ar-Controls) · [فارسی](fa-Controls) · [ไทย](th-Controls)

> 共用截圖顯示的是英文介面。

# 控制

Smart! 控制位於**選項 > 按鍵綁定 > “Smart! 模組控制”**，可自行重新綁定。（Smart! Camera 的按鍵位於旁邊的 **“Smart! Camera 控制”**區域。）

## 選擇控制方式

| 功能 | Smart 面板 | 世界內控制與反饋 |
|---|---|---|
| 網格與變換 | **K → 縮放**：直接設定數量、間距、臺階、交錯和旋轉 | 修飾鍵 + 滾輪或數字鍵盤；HUD 顯示目前目標與數值 |
| 自動連接 | 對應連接區域；`U` 可在支持的建築上打開連接設定 | 生成的路線和流向箭頭顯示在預覽中；正常使用建造槍即可建造 |
| 延伸 | **K → 延伸 → 選擇來源**；來源摘要、方向和放置控制 | 懸停匹配來源仍是快捷方式；不加修飾鍵的滾輪切換方向；縮放控制重複模組 |
| 行走 | **K → 行走**：區段、路線和連接控制 | 用文檔所述行走控制轉向；HUD 顯示目前區段與路線 |
| 升級 | **K → 升級**：半徑／網路、目標、掃描、等級和材料檢查 | 網路的**選擇目標**臨時接受一次世界點擊；HUD 並非升級表單 |
| 還原 | **K → 還原**：網格預設與模組 | 載入後用縮放控制調整預覽；`U` + `Num 9/3` 切換最近還原項 |
| HUD/Camera 佈局 | `F8` 打開佈局編輯 | 解鎖時拖動／縮放；**完成／鎖定**後提交；Camera 模式／縮放也有獨立按鍵 |

只提供適用於手持建築的控制。HUD 是即時反饋，並非另一個直接輸入面板。以下預設鍵均可重新綁定；操作流程和限制見各功能頁。

![縮放面板支援在世界預覽旁直接輸入放置數值。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

面板支援直接輸入數值；滾輪與鍵盤也能調整同一放置操作，HUD 會提供回饋。

## 預設按鍵

| 按鍵 | 作用 |
|-----|--------------|
| `K` | 開啟或關閉共用的縮放 / 延伸 / 行走 / 升級 / 還原視窗 |
| `F8` | 編輯 HUD 佈局；安裝 Smart Camera 後可同時編輯 HUD 和鏡頭佈局 |
| `Num Decimal` | 切換本次會話的 Smart 建造輔助 |
| `Num 8` | 增大目前數值 |
| `Num 5` | 減小目前數值 |
| `Num 6` | 增加 Y 網格數量 |
| `Num 4` | 減少 Y 網格數量 |
| `Num 9` | 增加 Z 網格數量 |
| `Num 3` | 減少 Z 網格數量 |
| `X` | 按住後用共用控制或滑鼠滾輪調整 X |
| `Z` | 按住後用共用控制或滑鼠滾輪調整 Y |
| `X + Z` | 同時按住後用共用控制或滑鼠滾輪調整 Z |
| `;` | 按住進入間距模式 |
| `I` | 按住進入臺階模式 |
| `Y` | 按住進入交錯模式 |
| `,` | 按住進入旋轉模式 |
| `Num 0` | 切換目前模式的軸 |
| `U` | 在生產建築上選擇配方；在適用建築上設定連接或標誌牌支架 |
| `Num 1` | 切換方向箭頭 |
| `Mouse Wheel` | 調整目前 Smart 模式；沒有 Smart 模式時執行原版旋轉 |

## 臨時禁用 Smart

按 **Num Decimal** 切換本次會話的 Smart 建造輔助。禁用時會取消目前 Smart 預覽。重新選擇配方即可正常放置，包括超出 Smart 放置大小限制的原版藍圖。再次按同一鍵可重新啟用輔助。

已儲存的模組設定保持不變。此選擇在切換配方和收起建造槍後保留，多人遊戲中的每位玩家分別控制自己的輔助。如果鍵盤沒有數字鍵盤，可在選項中重新綁定**切換 Smart（會話）**。它與下述雙擊 Num 0 快捷方式不同。

完整流程見 [Smart 輔助](zh-Hant-Smart-Assistance)。

## 基本縮放

僅縮放網格時：

- `Num 8` / `Num 5` 修改 X。
- `Num 6` / `Num 4` 修改 Y。
- `Num 9` / `Num 3` 修改 Z。

使用滑鼠滾輪縮放時，按住 `X`、`Z` 或同時按住兩者。

## 模式鍵

按住某些鍵可臨時改變增加／減少控制的作用。

| 按住 | 模式 | 用途 |
|------|------|------------|
| `;` | 間距 | 增減間隙 |
| `I` | 臺階 | 逐行或逐列抬高 |
| `Y` | 交錯 | 偏移行或層 |
| `,` | 旋轉 | 形成水平弧線 |
| `U` | 配方 | 選擇或清除配方 |

按住其中一個模式鍵時，用 `Num 8`、`Num 5` 或滑鼠滾輪調整數值。按 `Num 0`，或快速**重新點按目前按住的模式鍵**，可切換此模式編輯的軸，無需伸手按數字鍵盤。

## 交錯：堆疊與平面

交錯有四種模式，分為兩類：

- **堆疊**——隨高度上升而傾斜的垂直堆疊。
- **平面**——沿長度逐漸橫向偏移的一行。

`Num 0` 在堆疊和平面間切換，重新點按交錯鍵（`Y`）切換同類內的方向，`Num 9` / `Num 3` 可直接跳至堆疊或平面。

## 相對於玩家的控制（可選）

在模組設定（建築行為）中開啟**相對於玩家的控制**後，建造會跟隨你的視線方向，而不是固定的方位軸：

- **滑鼠滾輪**朝你面對的方向擴展建造。
- 數字鍵盤變為**方位控制**：`Num 8` / `Num 5` 遠離／朝向你，`Num 6` / `Num 4` 向右／向左，`Num 9` / `Num 3` 向上／向下。
- 按住變換模式時，HUD 顯示滾輪驅動的方向：**前後**、**橫向**或**垂直**；快速重新點按模式鍵可在它們之間切換。

預設關閉，因此啟用之前經典控制不會變化。Smart 面板始終使用固定的 X/Y/Z。

## 旋轉支架與路線控制

啟用相對於玩家後，對於垂直的管線／超疾管道牆面管路，**X+Z + 滾輪**執行垂直縮放，**Z + 滾輪**執行橫向縮放。面板繼續提供建築 X/Y/Z；箭頭顯示旋轉後的方向。原版柱子的控制同樣跟隨其有效的傾斜坐標系。

行走使用相對於區段的前進、線路、層級、轉彎、抬升和偏移控制。相對於玩家不會重新映射這些路線含義。要開始或繼續管線總線，請手持**匹配的堆疊式支架**，而非管線／輸送帶配方本身。見 [Smart 行走](zh-Hant-Smart-Walking)。

鏡頭預設鍵：`[` 切換建造鏡頭角度，`]` + 滾輪調整距離，**F8** 進入／退出佈局編輯。每項操作都可重新綁定。編輯模式之外，覆蓋層不會攔截放置點擊。提供絕對世界位姿的鏡頭採用來源模組的瞄準控制，而非建造鏡頭角度鍵。

## 重複最近的還原項

按住 `U` 並按 `Num 9` 可瀏覽本次會話套用過的 Smart 還原預設（最新優先），按 `Num 3` 可返回。每項都會像在 Smart 面板中按**套用**一樣進入待放置狀態，所以反覆放置同一還原項只需瞄準、點擊、`U` + `Num 9`、再次瞄準、點擊。

## 雙擊 Num 0

未按住模式鍵時，雙擊 `Num 0` 可切換目前會話的 Smart 自動連接與延伸功能。當 Smart! 試圖輔助而你只想進行一次正常放置時，這很有用。

---

_最後更新：2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0（發布草稿）_

---

<!-- localized-navigation -->

**Smart!**

[首頁](zh-Hant-Home) · [快速入門](zh-Hant-Quick-Start) · [影片與教程](zh-Hant-Videos-and-Tutorials) · [控制](zh-Hant-Controls) · [手柄與 Steam Deck](zh-Hant-Controller-and-Steam-Deck) · [Smart 面板與 HUD](zh-Hant-Smart-Panel-and-HUD) · [常見問題](zh-Hant-FAQ) · [功能圖集](zh-Hant-Feature-Gallery) · [建築圖集](zh-Hant-Buildable-Gallery)

**功能**

[Smart 輔助](zh-Hant-Smart-Assistance) · [網格縮放](zh-Hant-Grid-Scaling) · [變換](zh-Hant-Transforms) · [自動連接](zh-Hant-Auto-Connect) · [輸送梯輔助自動連接](zh-Hant-Lift-Assisted-Auto-Connect) · [輸送梯網格](zh-Hant-Conveyor-Lift-Grids) · [抽水機](zh-Hant-Water-Extractors) · [藍圖](zh-Hant-Blueprints) · [延伸](zh-Hant-Extend) · [Smart 行走](zh-Hant-Smart-Walking) · [Smart 還原](zh-Hant-Smart-Restore) · [Smart 升級](zh-Hant-Smart-Upgrade) · [Smart 拆除](zh-Hant-Smart-Dismantle) · [Smart Camera](zh-Hant-Smart-Camera) · [面向模組作者的鏡頭集成](zh-Hant-Smart-Camera-Integration)

**參考**

[術語表](zh-Hant-Glossary) · [支持的建築](zh-Hant-Supported-Buildings) · [設定參考](zh-Hant-Settings-Reference) · [相容性與多人遊戲](zh-Hant-Compatibility-and-Multiplayer) · [常見問題](zh-Hant-FAQ) · [歷史與致謝](zh-Hant-History-and-Credits) · [支持開發](zh-Hant-Support-Development) · [故障排查](zh-Hant-Troubleshooting) · [截圖清單](zh-Hant-Screenshot-Checklist)
