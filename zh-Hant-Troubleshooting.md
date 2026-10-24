[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# 故障排查

來自 Discord 和發布歷史的更多常見問題見[常見問題](zh-Hant-FAQ)。

## Smart! 控制沒有反應

檢查以下事項：

- 正在手持建造槍。
- 有活動的建築全息預覽。
- Smart! 控制仍綁定在選項 > 按鍵綁定 > “Smart! 模組控制”下。
- 未在搜索框或其他介面中輸入。
- Smart! 模組已啟用。

預設面板鍵：`K`。

## 滑鼠滾輪旋轉而不是縮放

沒有活動 Smart 模式時，這是正常現象。除非按住 Smart 修飾鍵或模式鍵，否則 Smart! 會把滑鼠滾輪留給原版旋轉。

用滑鼠滾輪縮放：

- 按住 `X` 調整 X。
- 按住 `Z` 調整 Y。
- 按住 `X + Z` 調整 Z。

用滑鼠滾輪調整變換：

- 按住 `;` 調整間距。
- 按住 `I` 調整臺階。
- 按住 `Y` 調整交錯。
- 按住 `,` 調整旋轉。

## 自動連接跳過了某些內容

無法安全建立連接時，自動連接會將其跳過。

發生時，Smart! HUD 會在瞄準期間顯示簡短摘要，例如*“跳過 2 條輸送帶連接：坡度過大”*，讓你知道哪些沒有連接及其原因。有些自動連接流程只省略無效連接；要求完整驗證路線的流程可能阻止整個放置操作。請閱讀目前預覽資訊和報價。

輸送帶和管線可在遊戲本身允許手動放置的任何位置連接，因此現在只有確實無法布線時才會出現“坡度過大”或“形狀無效”，而不會僅因接口角度難處理就出現。若連接被跳過，通常手動建造同一條輸送帶或管線也無法完成。

常見原因：

- 自動連接已禁用。
- 等級設定不正確。
- 接口**太遠**。
- 輸送帶**坡度過大**，無法建造（遊戲本身也會拒絕）。
- 輸送帶形狀**無效**（規劃的曲線無法建造）。
- 接口方向不相容。
- 分配器之間的一條**線路**無法完成。
- 電線桿沒有空閒連接槽。

若因坡度過大或距離過遠跳過連接，稍微將網格移離建築，或減小層間高度偏移，通常可使其進入有效範圍。嘗試放置更小測試佈局，確認預覽卡在哪一部分。

## 延伸不啟動

檢查以下事項：

- 延伸已啟用。
- 正在瞄準現有來源建築。
- 手持匹配的建築。
- Smart! 嘗試延伸的方向有空間。
- 未雙擊 `Num 0` 在本次會話中禁用 Smart 自動連接和延伸。

## Smart 升級似乎卡住或有風險

大型輸送帶和輸送梯升級完成後，請稍等片刻。傳送網路可能需要時間穩定。

若超大規模升級後診斷仍顯示異常，請先儲存並重新載入，再嘗試更多修復操作。

## 手持管線或輸送帶時無法使用行走

關閉面板，裝備匹配的**堆疊式支架**，瞄準現有開放端點，再打開 **K → 行走**。檢查繼續摘要。不要先放新的起始支架。牆面／地板附著點，以及不明確或已占用端點，不能用於繼續總線。見 [Smart 行走](zh-Hant-Smart-Walking)。

## Camera 啟用狀態或佈局似乎沒有變化

原版選單會隱藏鏡頭畫面。修改啟用狀態後請繼續遊戲。Camera 2.0 中顯式的**所有存檔**編輯包含目前世界的已儲存覆蓋；局部例外請選擇**此存檔**。選單設定立即儲存，而拖動的佈局／HUD 更改需要**完成／鎖定**。共用取消操作會丟棄待提交佈局編輯。這些設定無需重新載入世界。

## 報告問題

報告問題時請包含：

- 嘗試建造的內容。
- 建築名稱。
- 網格大小。
- 當時啟用的 Smart 功能。
- 是否涉及自動連接或延伸。
- 單人或多人遊戲。
- 多人時是主機還是客戶端。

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
