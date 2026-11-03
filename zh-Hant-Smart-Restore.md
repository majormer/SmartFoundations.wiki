[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> 共用截圖顯示的是英文介面。

# Smart 還原

Smart 還原儲存你的 Smart! 設定，供以後重複使用、分享，或每次以相同方式再次放置整套工廠模組。在共用的 [Smart 面板](zh-Hant-Smart-Panel-and-HUD)中打開 **K → 還原**。其兩個子標籤為**網格預設**和**模組**。

它回答了“我花了很久調好這個佈局，怎麼找回來？”這個問題。

![還原任務中的網格預設和模組子標籤](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## 網格預設

網格預設將 Smart 面板中的全部設定儲存為帶名稱的預設，一鍵即可重新載入：

- 網格大小（X、Y、Z）。
- 間距、臺階、交錯與旋轉。
- 建築及選定生產配方。
- 自動連接設定。

網格預設標籤可用於：

- **從面板儲存**——為目前面板設定命名並儲存為預設。
- **載入到面板**——把已儲存預設載入回面板，建造前微調或直接套用。
- **匯出代碼／匯入代碼**——以代碼形式分享預設，或載入別人分享的預設。

每個預設都顯示易懂的內容摘要（建築、網格、變換、配方），方便一眼區分。

## 模組

模組捕獲整個**延伸匯流佈局**：一套相連的建築及其輸送帶、管線、輸送梯、分配器和電力，可重複放置。

- 當您預覽或建造 Smart [Extend](zh-Hant-Extend) 後，它會進入標籤頂部的 **Extend 剪貼簿**。**儲存為模組** 會將該捕獲的佈局轉換為命名的、可重複使用的模組。
- 使用 **載入模組** 來重建已儲存的模組佈局：建造槍可以自動開啟其來源建築，並顯示即時預覽，您可以 **蓋印**（發射以放置，可重複）並 **滾動縮放** 即時調整。
- 由於還原的模組不像新的縮放 Extend 那樣鎖定在一側，您可以在放置前沿其軸 **向任一方向重新縮放運行** — 向一個方向滾動以向該方向增長，向另一個方向滾動以向另一方向增長。
- **匯出代碼 / 匯入代碼** 以與預設相同的方式共享模組。

每個模組顯示部件摘要（輸送帶、管線、分配器等數量），讓你了解將重建什麼。

![模組分頁展示了已擷取的製造機配置及對應的儲存項目，旁邊是來源建築。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

模組分頁展示了已擷取的製造機配置及對應的儲存項目，旁邊是來源建築。

## 層與已儲存模組

用**網格 Z**在更多樓層重複已儲存模組，用 **Z 間距**調整樓層間隔。每層以正常材料成本重建捕獲的工廠和基礎設施。

縮放延伸後儲存會捕獲**一個完整模組**，以便在還原中再次重複。若舊模組包含多餘電線桿／電線或無法識別電線端點，請從可運作佈局重新捕獲。現有儲存佈局不會自動改寫。

管線地板孔在正確樓層保留捕獲的頂部和底部附著關系。電線保留每個接電樁表面及其可用槽位。超出正常遊戲距離的電線會使還原預覽無效；建造前請縮小間距或調整佈局。來源佈局或材料報價發生變化時，也可能需要重新選擇來源。

抽水機模組保持水平，且為每個子項驗證水深和地形。關聯路線支架保留捕獲的放置狀態。還原不會允許任意複製其他模組的工廠建築。

**載入到面板**載入可編輯的放置數值，不會建造已儲存網格。**載入模組**使捕獲佈局進入待放置狀態。建造前請閱讀選中條目的摘要和材料報價。

## 面板與世界控制

使用 **K → 還原**儲存、選擇、載入、導入或導出佈局。載入後，用縮放面板或滾輪／數字鍵盤控制調整放置；HUD 顯示結果網格與目前調整項。使用建造槍按顯示成本建造。

若不重新打開面板就切換最近套用的還原項，請按住 `U`，按 `Num 9` 選擇下一個最近預設，或按 `Num 3` 返回。參閱[控制](zh-Hant-Controls)。

## 分享不會繞過進度

共享預設與模組在導入或套用前會檢查目前解鎖狀態。如果需要尚未解鎖的建築、配方、輸送帶或管線等級、輸送梯、輸送帶分流器、輸送帶匯流器、電力部件或其他部件，Smart! 會拒絕，而非允許建造不能手動放置的內容。

這樣可確保共享設定遵守規則：導入絕不會跳過進度。

## 輸送帶內容與完成度

儲存的模組描述建造和設定；它們不會複製即時輸送帶貨物。在放置前審查完整的材料報價。如果操作報告操作尚未完成，請在重試前檢查已放置的內容；取消操作並不保證撤銷已執行的建造。

## 另請參閱

- [延伸](zh-Hant-Extend)——模組標籤捕獲其匯流佈局的功能。
- [Smart 面板與 HUD](zh-Hant-Smart-Panel-and-HUD)——還原標籤所在位置。
- [網格縮放](zh-Hant-Grid-Scaling)與[變換](zh-Hant-Transforms)——網格預設儲存的內容。

---

_最後更新：2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[首頁](zh-Hant-Home) · [快速入門](zh-Hant-Quick-Start) · [影片與教程](zh-Hant-Videos-and-Tutorials) · [控制](zh-Hant-Controls) · [手柄與 Steam Deck](zh-Hant-Controller-and-Steam-Deck) · [Smart 面板與 HUD](zh-Hant-Smart-Panel-and-HUD) · [常見問題](zh-Hant-FAQ) · [功能圖集](zh-Hant-Feature-Gallery) · [建築圖集](zh-Hant-Buildable-Gallery)

**功能**

[Smart 輔助](zh-Hant-Smart-Assistance) · [網格縮放](zh-Hant-Grid-Scaling) · [變換](zh-Hant-Transforms) · [自動連接](zh-Hant-Auto-Connect) · [輸送梯輔助自動連接](zh-Hant-Lift-Assisted-Auto-Connect) · [輸送梯網格](zh-Hant-Conveyor-Lift-Grids) · [抽水機](zh-Hant-Water-Extractors) · [藍圖](zh-Hant-Blueprints) · [延伸](zh-Hant-Extend) · [Smart 行走](zh-Hant-Smart-Walking) · [Smart 還原](zh-Hant-Smart-Restore) · [Smart 升級](zh-Hant-Smart-Upgrade) · [Smart 拆除](zh-Hant-Smart-Dismantle) · [Smart Camera](zh-Hant-Smart-Camera) · [面向模組作者的鏡頭集成](zh-Hant-Smart-Camera-Integration)

**參考**

[術語表](zh-Hant-Glossary) · [支持的建築](zh-Hant-Supported-Buildings) · [設定參考](zh-Hant-Settings-Reference) · [相容性與多人遊戲](zh-Hant-Compatibility-and-Multiplayer) · [常見問題](zh-Hant-FAQ) · [歷史與致謝](zh-Hant-History-and-Credits) · [支持開發](zh-Hant-Support-Development) · [故障排查](zh-Hant-Troubleshooting) · [截圖清單](zh-Hant-Screenshot-Checklist)
