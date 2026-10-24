[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> 共用截圖顯示的是英文介面。

# Smart 行走

行走逐段創建相連路線。可用於輸送帶總線、管線、超疾管道、鐵軌和車輛路徑。它在建造前預覽路線，並為新建內容收取正常材料。

![空曠平臺上帶轉彎和抬升的三線管線行走](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## 開始新路線

1. 按類別裝備**可疊式輸送帶支架**、**可疊式管線支架**或**可疊式超疾管支架**。對於鐵軌或車輛路徑，選擇對應原版建築。
2. 瞄準有效起始位置，然後打開 **K → 行走**。僅支持路線的建築直接打開此任務。
3. 添加並控制區段。檢查整個預覽，再使用建造槍建造。

## 繼續現有總線

僅手持管線或輸送帶不是入口。即使要從現有管線或輸送帶繼續，也請**裝備匹配的堆疊式支架**。

1. 關閉面板並裝備該支架。
2. 瞄準現有線路的**開放端點**，或端點處相容的堆疊式支架。
3. 打開 **K → 行走**，不要放置新的起始支架。
4. 檢查**繼續**摘要：線路數、層數和間距應描述你要繼續的總線。
5. 推進新路線，建造前檢查連接。

Smart 可識別規則橫截面，例如四條並排線路、3×3 總線或相容的手動網格。起始段必須水平，端點必須開放且明確。牆面／地板附著不支持。被占用端點或不規則排列不是有效繼續目標。水平起始段之後的延伸可以爬升。

現有線路和支架保持原位；僅對新建內容收取材料。

## 添加線路並向後延伸

增加所繼續總線的線路數或層數即可添加更多線路。例如從四線繼續並增至六線：原有四線保持不變，Smart 為新增線路補上缺失的起始支架和新路線部件。擴展並不限於另外兩線。

建造後，從新增線路開放的起點繼續，向後延伸到來源。各線的傳送流向保持不變，包括輸送帶朝相反方向運作的總線。請檢查流向箭頭；反向行走不能反轉現有輸送帶的運輸方向。

## 控制與編輯

| 控制 | 行走操作 |
|---|---|
| 前進／縮放 X | 添加區段；減少則移除最後區段 |
| 縮放 Y / Z | 支持時調整總線線路數／層數 |
| 間距 | 區段前進距離 |
| 旋轉 | 轉彎 |
| 臺階 | 上升或下降 |
| 交錯 | 橫向偏移 |

預設鍵見[控制](zh-Hant-Controls)。行走是**相對於區段**的；相對於玩家的縮放不會改變這些路線含義。Smart Camera 可跟隨前端區段，讓你留在起點。

行走標籤列出各區段的**前進、轉彎、抬升、偏移**與**預覽出口**朝向。編輯較早區段可重新塑造其餘預覽。關閉**立即套用區段編輯**時，可見數值在按套用前保持暫存。等級、路由及支持的流向／樣式偏好等連接選項即時生效，並單獨標註。

![行走區段表、預覽朝向及即時連接選項](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## 各類別規則

- 輸送帶保留原版流向、跨度和坡度限制。輸送帶無法爬升時請單獨使用輸送梯。
- 管線和超疾管道遵循各自的原版路由限制。它們沒有輸送帶式物品流向。
- 鐵軌彎道使用原版風格路由，**100 m 上限適用於整條彎曲鐵軌**，不只是端點間直線距離。必要時縮短轉彎或拆成更多區段。獨立線路保留各自車擋。
- 車輛路徑是有向路線。連接合適的空閒端點並使用正確行駛方向。若要用載具測試完成的路線，請提供原版所需的車站連接、燃料、電力和時刻表；僅有可見路徑並不等於運輸服務正在運作。

## 建造或取消

使用建造槍提交新路線。缺少材料、端點已變化或不符合原版規則的區段會阻止建造；修正預覽後再試。取消或收起建造槍可丟棄未建造路線。切換任務若會丟失路線，將發出警告。

行走在本地預覽，多人遊戲中由權威遊戲端檢查建造。現有路線對象仍為普通 Satisfactory 建築。見[相容性與多人遊戲](zh-Hant-Compatibility-and-Multiplayer)。

## 運輸預覽示例

![空曠平臺上的鐵軌行走彎道及其引入段。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

空曠平臺上的鐵軌行走彎道及其引入段。

![較高的側視角區分直線車輛路徑區段與其彎曲延伸。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

較高的側視角區分直線車輛路徑區段與其彎曲延伸。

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
