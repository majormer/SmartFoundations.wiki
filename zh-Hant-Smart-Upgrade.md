[English](Smart-Upgrade) · [Deutsch](de-Smart-Upgrade) · [Español](es-Smart-Upgrade) · [Français](fr-Smart-Upgrade) · [Italiano](it-Smart-Upgrade) · [日本語](ja-Smart-Upgrade) · [한국어](ko-Smart-Upgrade) · [Polski](pl-Smart-Upgrade) · [Português (Brasil)](pt-BR-Smart-Upgrade) · [Русский](ru-Smart-Upgrade) · [Türkçe](tr-Smart-Upgrade) · [简体中文](zh-Hans-Smart-Upgrade) · [繁體中文](zh-Hant-Smart-Upgrade) · [Български](bg-Smart-Upgrade) · [Magyar](hu-Smart-Upgrade) · [Norsk](no-Smart-Upgrade) · [Українська](uk-Smart-Upgrade) · [Tiếng Việt](vi-Smart-Upgrade) · [العربية](ar-Smart-Upgrade) · [فارسی](fa-Smart-Upgrade) · [ไทย](th-Smart-Upgrade)

> 共用截圖顯示的是英文介面。

# Smart 升級

Smart 升級幫助你在解鎖更好等級後替換舊基礎設施。

需要升級大量輸送帶、輸送梯、管線或電線桿，又不想逐個手動替換時使用。

## 可升級的內容

| 類型 | 支持情況 |
|------|-----------|
| 輸送帶 | 支持，Mk1–Mk6 |
| 輸送梯 | 支持，Mk1–Mk6 |
| 管線 | 支持，Mk1–Mk2 |
| 電線桿 | 支持，Mk1–Mk3 |
| 牆面電接頭 | 支持，Mk1–Mk3 |
| 採礦機 | 僅升級；保留原版資源節點 |
| 輸電塔 | 僅用於掃描／遍歷上下文 |

## 基本流程

1. 手持支持的建築打開 **K → 升級**。輸送帶、管線和電線可直接打開此任務。
2. 選擇掃描模式。
3. 掃描附近物體或相連網路。
4. 選擇類別和目標等級；網路掃描時還可選擇單一來源等級，只升級該等級。
5. 檢查材料成本。
6. 執行升級。

手持電線桿和牆面電接頭仍打開普通 Smart 面板，以便縮放。升級它們時，請手持電線打開 Smart 升級，或使用掃描模式。

## 掃描模式

Smart 升級可掃描：

- 你周圍一定半徑。
- 用半徑 `0` 掃描全圖。
- 從錨點建築開始的相連網路。

想升級一條輸送帶、管線或電網而不影響附近無關物體時，網路遍歷十分有用。對於**網路**，按**選擇目標**，然後在面板外點擊世界中的目標建築。面板本身不會穿透點擊。一次目標點擊完成選擇；Escape 取消。無效命中保留舊目標。選擇新目標會清除舊掃描和報價，因此升級前請重新掃描。手持等級不會決定目標網路。遍歷沿管線穿過十字和 T 形連接器，並在升級後刷新。

## 指定來源與目標等級

網路掃描列出相連線路中發現的等級，讓你選擇升級哪些：

- 點擊具體等級，例如 **Mk.2**，只將**該等級**升級到目標。可把 Mk.2 輸送帶升為 Mk.3，而不動 Mk.4。
- 選擇**所有等級**，將所有與目標不同的輸送帶、輸送梯或管線變為所選等級。這可在同一線路中同時升級某些等級並降級另一些等級。

這與半徑掃描已有的等級控制一致。

## 降級物流設施

選擇已解鎖的較低目標等級，可降級輸送帶、輸送梯或管線。具體來源等級行只改變該等級；**所有等級**改變所選網路中每個不同的物流等級。

電線桿和牆面電接頭仍只能升級，即使選擇所有等級也一樣。降級使用下述相同的替換成本與返還計算。

## 成本與返還

Smart 升級計算新物品成本並扣除舊物品返還。它按正常偏好使用背包和中央存儲。

若返還材料溢出，Smart! 可在你附近生成拆除箱。

## 保留拆除組

**保留拆除組**預設開啟。受支持的替換保留原來的 Smart 組，包括僅一座建築的組。在藍圖設計器內保留原版設計器歸屬。關閉該選項會跳過 Smart 成員關系轉移，不會剝離原版替換已保留的歸屬。

採礦機及電力／容量類建築僅可升級。物流降級仍適用於輸送帶、輸送梯和管線。替換遭拒或資源不足時，原建築保持原位。

## 傳送系統提醒

Smart! 協調輸送帶和輸送梯的替換，涉及原生輸送帶所有權和物品傳輸。現有貨物屬於替換操作；不得重複或丟棄。預檢失敗會使原始物件保持不變。一旦建造開始，未完成或取消的操作並不保證完全回滾。如果 Smart! 報告操作尚未完成，請檢查結果並在重試前保留遊戲日誌。存檔/重載並非保證的修復方法。

## 遊戲內示例

![選定的半徑結果在升級前顯示目標等級和材料結算。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-materials.png)

選定的半徑結果在升級前顯示目標等級和材料結算。

![網路升級已選擇現有輸送帶並顯示掃描結果。掃描不消耗材料。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-network.png)

網路升級已選擇現有輸送帶並顯示掃描結果。掃描不消耗材料。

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
