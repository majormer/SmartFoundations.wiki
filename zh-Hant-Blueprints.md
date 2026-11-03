[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> 共用截圖顯示的是英文介面。

# Smart! 藍圖

在 Smart 網格中重複已儲存的藍圖，並連接相鄰副本之間的相容端點。每個副本仍是獨立的原版藍圖；Smart 按正常建造成本添加副本之間的連接。

## 設計所需的連接

在希望連接的邊緣保留**開放末端**：輸送帶、管線、超疾管道、鐵軌末端，或有方向的車輛路徑端點。機器或分配器端口本身並不意味著要連接附近所有匹配端口。請保留明確且相容的端點，並檢查預覽。

1. 在原版藍圖設計器中儲存可重複的模組。
2. 在建造槍中選擇該藍圖。
3. 擴大網格並調整間距。
4. 檢查接縫預覽和材料總成本，然後建造。

## 支持的接縫

| 類別 | 檢查事項 |
|---|---|
| 輸送帶 | 相容的開放末端與物品流向；原版跨度、彎曲和坡度限制 |
| 管線 | 匹配的開放端點；原版路由與長度限制 |
| 超疾管道 | 相容的開放端點；連續路線和已供電的入口 |
| 鐵軌 | 空閒的匹配端點；符合原版規則的彎曲，整條樣條長度不超過 100 m |
| 車輛路徑 | 相容的有向空閒端點；保留行駛方向和原版路徑有效性 |
| 電力 | 匹配、符合條件且有容量的接口；同時啟用電力自動連接 |

連接可跨越相鄰行和列。垂直管線或超疾管道端點可連接相容的堆疊副本。現有內部連接會保留；端點被占用、關系不明確或無效時，不會據此憑空生成路線。

## 使用輸送梯末端堆疊藍圖

沒有符合條件的開放輸送梯末端時，堆疊副本使用配置的預設 **Z 間距**。

存在輸送梯末端時，Smart 會尋找尚未連接、朝向相反且傳送流向相容的輸送梯端點，並嘗試用**整個網格共用的一個 Z 間距**對齊堆疊副本。若原版輸送帶規則允許，連接的輸送帶可稍有坡度；端點不必處於完全水平的直線上。

這不是為每條線路單獨設定 Z 偏移，也不會連接每個機器端口。有衝突或不明確的末端不能定義多個不同的層高。請檢查選定的間距與接縫預覽，不要假定所有末端都能連接。輸送梯放置、輸送帶坡度、長度、解鎖和材料仍受原版規則限制。

## 間距與設定

在**建築行為**下分別設定**藍圖預設 X/Y/Z 間距（m）**。預設為 1 m；設為 0 可緊密平鋪。面板中的目前間距覆蓋值在本次藍圖會話中有效；切換藍圖或收起建造槍會還原配置的預設值。如上所述，輸送梯末端對齊可為符合條件的堆疊佈局確定共用的 Z 間距。

**藍圖接縫自動連接**獨立於普通的附近輸送帶/管線自動連接。電力接縫還要求啟用**電力自動連接**。內部電線占用接口容量，每個牆面電接頭表面有各自的接口。原本獨立的內部電路保持獨立。

## 歸屬、限制與多人遊戲

每個副本都可獨立拆除。在原版設計器內部，允許的 Smart 建造內容歸該設計器所有；Smart 不會允許放置設計器拒絕的建築。

「建築行為」下的「藍圖放置安全限制」預設為啟用。對於遠端多人遊戲客戶端，它會阻擋估計超過 2,000 個建築物的藍圖網格，計算時包含原始物件及所有副本。您可以即時停用此設定以嘗試更大的放置，但會增加凍結、斷線和失敗的風險。正常的材料、放置和建造負載檢查仍然適用。如果放置被拒絕，請分小段進行建造。

多人遊戲採用伺服器權威驗證，並按正常成本建造。端點變化或資源不足可能使原先有效的預覽失效。請參閱[自動連接](zh-Hant-Auto-Connect)和[相容性與多人遊戲](zh-Hant-Compatibility-and-Multiplayer)。

## 輸送梯末端堆疊示例


![兩個工廠藍圖樓層，每層均有一台製造機與外置輸送梯。Smart! 將下層的輸出輸送梯連接至上層的輸入輸送梯。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

兩個工廠藍圖樓層，每層均有一台製造機與外置輸送梯。Smart! 將下層的輸出輸送梯連接至上層的輸入輸送梯。

將輸送梯放在工廠樓板外側，避免井道與外殼和重複放置的建築重疊。在樓層邊界保留相容且未連接的輸入端與輸出端。Smart! 可據此選擇統一的樓層間距並連接各複本。此圖僅展示連接配置；仍需設定生產配方與供電。

## 鐵軌與車輛路徑的銜接

![前景中，Smart! 以中間的軌道區段連接兩個鐵軌藍圖模組。兩側外端與兩處接點均清晰可見。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

前景中，Smart! 以中間的軌道區段連接兩個鐵軌藍圖模組。兩側外端與兩處接點均清晰可見。

在每個預定邊界保留一個未連接的鐵軌端點。連接軌道必須符合原版的曲率與長度限制。僅在視覺上對齊還不夠，請確認預覽確實連接了兩端。

![具有方向性的車輛路徑路段連接相鄰的藍圖複本。箭頭清楚顯示兩條平行車道的行駛方向相反。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

具有方向性的車輛路徑路段連接相鄰的藍圖複本。箭頭清楚顯示兩條平行車道的行駛方向相反。

裝備車輛路徑即可查看方向箭頭。將出發端連接至相容的到達端；僅僅靠近並不能形成有方向的路線。此處的顏色是建造工具對現有路段的顯示，並非新建的行走路線。此近景重點展示複本之間的連接。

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
