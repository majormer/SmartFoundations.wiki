[English](Water-Extractors) · [Deutsch](de-Water-Extractors) · [Español](es-Water-Extractors) · [Français](fr-Water-Extractors) · [Italiano](it-Water-Extractors) · [日本語](ja-Water-Extractors) · [한국어](ko-Water-Extractors) · [Polski](pl-Water-Extractors) · [Português (Brasil)](pt-BR-Water-Extractors) · [Русский](ru-Water-Extractors) · [Türkçe](tr-Water-Extractors) · [简体中文](zh-Hans-Water-Extractors) · [繁體中文](zh-Hant-Water-Extractors) · [Български](bg-Water-Extractors) · [Magyar](hu-Water-Extractors) · [Norsk](no-Water-Extractors) · [Українська](uk-Water-Extractors) · [Tiếng Việt](vi-Water-Extractors) · [العربية](ar-Water-Extractors) · [فارسی](fa-Water-Extractors) · [ไทย](th-Water-Extractors)

> 共用截圖顯示的是英文介面。

# 抽水機

抽水機支持水平 Smart 網格、延伸和還原。目標位置必須保持為有效水域放置點。

## 縮放或延伸一排

選擇抽水機，用 X/Y 網格數量和間距形成水平佈局。要延伸，請手持匹配的抽水機並瞄準現有抽水機，建造前檢查複製的抽水機及受支持管線連接。方向與捕獲模組控制見[延伸](zh-Hant-Extend)。

每個子項都使用 Smart 縮放已有的水深和地形檢查。第一座抽水機有效不代表其他目標位置有效。將整排移到淺水或地形上可能使其無效。

![水平方向的兩個抽水機 Smart 預覽，旁邊顯示縮放控制，垂直重複已禁用。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

此 **2×1×1** 預覽在實際水面中水平重複兩個抽水機。兩個目標位置均通過放置驗證；**網格 Z** 和**間距 Z** 已禁用。藍色預覽尚未建造，圖中沒有管線匯流佈局。此示例已啟用電力鏈式連接。

## 連接輸出口

水平放置抽水機網格後，沿輸出口對齊一排數量相同的管線接頭。啟用管線自動連接後，在建造前檢查短支管與共用主管線。整條路線都應避開岸邊與岩石。一般放置規則與材料費用仍然適用。

![兩台水平重複放置的抽水機，透過自動連接產生的短支管接入同一條主管線。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

兩台水平重複放置的抽水機，透過自動連接產生的短支管接入同一條主管線。

此例展示已連接的配置。抽水機仍需供電才能運作。

## 選擇控制方式

對於水平網格，打開 **K → 縮放**並輸入**網格 X/Y** 和**間距 X/Y**，或使用[滾輪與數字鍵盤縮放控制](zh-Hant-Controls)。運作時 HUD 顯示網格和目前間距，世界預覽展示每座抽水機的去向。垂直網格控制不會啟用另一層水面。

延伸時，裝備匹配配方並瞄準相容的現有抽水機，再用面板或世界控制調整捕獲的行列。已儲存模組請使用下方還原流程。所有情況都應在使用建造槍前檢查各目標及其管線路由。

## 還原已儲存佈局

將支持的延伸佈局捕獲為模組，然後用 **K → 還原 → 模組 → 載入模組**重新預覽。重新檢查每個目標和完整材料成本；還原仍會驗證水域放置。

抽水機保持水平：不支持垂直網格及垂直延伸／還原層。此支持不會讓其他資源開采設施獲得自由放置縮放。採礦機可改用 [Smart 升級](zh-Hant-Smart-Upgrade)在原資源節點上升級。

---

_最後更新：2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0（發布草稿）_
