[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> 共用截圖顯示的是英文介面。

# 延伸

延伸用於複製已正常運作的部分。

你無需再建一排空機器，只需瞄準現有工廠模組，Smart! 就會預覽該模組的下一個副本。

## 何時使用延伸

已建成以下內容時可使用延伸：

- 一臺已連接輸送帶和電力的構筑站。
- 一段冶煉機生產線。
- 一個匯流模組。
- 一個已連接管線的生產區塊。

然後讓 Smart! 繼續重複該佈局。

## 基本用法

1. 手動建造一個可用模組，並在建造槍中裝備相同建築類型。
2. 打開 **K → 延伸**並按**選擇來源**。
3. 在面板之外點擊世界中的現有來源建築。選擇期間，相容來源會高亮。**Escape** 取消選擇；面板內點擊仍操作介面。
4. 檢查來源名稱、捕獲的附屬對象和重複數量。用**更改方向**及放置控制調整預覽。
5. 關閉面板，檢查擬建副本與材料報價，然後使用建造槍正常建造。

選擇來源不會建造任何東西。未命中時保留之前的預覽。替換來源或較復雜的未建造佈局時，丟棄前會要求確認。所選來源保持固定以便檢查，直到取消放置、完成建造或更換配方。

**懸停快捷方式：**手持匹配建築時，直接瞄準現有來源即可自動觸發延伸。HUD 標明來源，並顯示目前面板中的**延伸**按鍵。無需打開標籤頁即可繼續使用此快捷方式。

相容的工廠建築和抽水機會提供此標籤頁。如果不可用，請先裝備與來源匹配的建築。

![延伸標籤頁在共用放置控制旁顯示所選來源和捕獲的附屬對象。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

**延伸**標籤頁顯示所選冶煉機和捕獲的附屬對象。**選擇來源**用於選擇另一個匹配建築；**更改方向**修改延伸側。現有網格與變換控制用於調整擬建副本。實體來源保持原位。

## 普通延伸示例

![現有冶煉機來源旁的一個活動延伸模組，包含複製的輸送帶和輸送帶支架。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

實體冶煉機是現有來源。青色冶煉機、輸送帶和支架為擬建副本；HUD 顯示**延伸 1×1**。這是尚未建造的預覽。

## 更改方向

延伸啟用時，只要未按住其他 Smart 模式鍵，滑鼠滾輪就會循環切換延伸方向。

## 面板、滾輪與鍵盤控制

通過 **K → 延伸 → 選擇來源**明確啟動，或使用懸停快捷方式。延伸標籤頁重複使用放置控制來調整網格數量、間距和支持的變換。也可使用與[網格縮放](zh-Hant-Grid-Scaling)相同的滾輪／數字鍵盤控制。未按住修飾鍵時，滾輪選擇延伸方向。運作時 HUD 標明長度／行數和目前調整項，便於建造前確認將發生的變化。

## 縮放延伸

縮放延伸結合延伸與網格控制。需要同一模組的多個副本或多行佈局時使用。

X 控制長度，Y 增加行數，**Z 控制垂直層數**。Z 間距調整樓層間距離。每層重複捕獲的水平工廠和物流佈局；Smart! 不會自動連接樓層間的輸送帶或管線。

間距、臺階和水平旋轉可調整結果。建造前檢查每一層。

### 縮放延伸示例

![同一現有冶煉機來源旁的三個活動縮放延伸模組。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

同一來源現在生成三個青色模組副本，包含其傳送路線和支架。HUD 顯示**延伸 3×1**，材料報價隨副本數增加。實體來源保持原位。

## 抽水機

[抽水機](zh-Hant-Water-Extractors)支持水平延伸和還原。每個子項都必須通過與縮放相同的水深和地形檢查。此功能不會啟用垂直抽水機網格，也不會允許其他資源開采設施自由放置。

## 延伸會複製什麼

根據來源模組和目前支持情況，延伸可能複製：

- 建築。
- 輸送帶和輸送梯。
- 輸送帶分流器和輸送帶匯流器。
- 管線和連接器。
- 關聯的輸送帶地面、堆疊、牆面與天花板支架，以及管線地面、堆疊與牆面支架。
- 配方。
- 電力連接。

建造前務必檢查預覽。僅複製受支持且已連接的部分；附近對象不會自動成為模組的一部分。副本保留捕獲的支架姿態和選定設定。

複製配方、能量晶體和薩莫斯環使用放置玩家的背包。已安裝的物品會保留；碎片或晶體不足時，複製的機器可能安裝較少物品。

在監聽伺服器中，客戶端的延伸或還原將其設定和建造狀態與主機手持預覽分開。兩名玩家應使用相同 Smart! 版本。

## 曲線與未完成操作

曲線 Extend 無法將模組放置回來源或較早的副本上。如果 HUD 報告與較早副本重疊，請減少數量或更改旋轉、間距或台階。此檢查可防止重複放置模組；它不是通用的碰撞偵測器。

副本不會複製現有輸送帶上的貨物。檢查報價的材料和產生的連接。如果操作報告操作尚未完成，請在重複操作前檢查世界；已完成的部件可能會保留。

## 檢查捕獲的佈局

延伸保留捕獲的路線形狀。重複前，除機器本體外也要檢查整個相連模組：若重複間隔對該佈局過小，來源中的長管線或輸送帶可能穿過相鄰副本。

相連工廠佈局示例見[功能圖集](zh-Hant-Feature-Gallery)。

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
