[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> 共用截圖顯示的是英文介面。

# 網格縮放

網格縮放是 Smart! 的主要功能，可將一個建造槍預覽變成多個建築。

適用於：

- 大面積基板平臺。
- 成排機器。
- 存儲牆。
- 重複的牆壁、斜坡、圍欄等簡單建築。

![網格數量及其對應的基板預覽](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## 使用方法

1. 裝備一種建築。
2. 瞄準第一個建築的放置位置。
3. 增加 X、Y 或 Z，直到預覽符合所需佈局。
4. 點擊一次即可建造整個網格。

Smart! 會在確認前顯示完整預覽。每個複製的建築都需要材料。

## 面板、滾輪與鍵盤控制

- **面板：**打開 **K → 縮放**，輸入 X/Y/Z **網格**數量，並使用各軸方向按鈕。若關閉即時放置編輯，請按**套用**。
- **滑鼠滾輪：**按住 `X` 調整 X、`Z` 調整 Y，或 `X + Z` 調整 Z，然後滾動。
- **數字鍵盤：**`8/5` 調整 X、`6/4` 調整 Y、`9/3` 調整 Z。

運作時 HUD 顯示網格和目前調整項。相對於玩家會改變世界內控制選擇方向的方式；面板保留網格 X/Y/Z。參閱[控制](zh-Hant-Controls)和[變換](zh-Hant-Transforms)。

## 理解 X、Y 與 Z

| 軸 | 通俗解釋 |
|------|-------------------|
| X | 相對於起始建築的前／後 |
| Y | 相對於起始建築的左／右 |
| Z | 向上／向下的層 |

具體方向跟隨建築旋轉。旋轉全息預覽時，網格也隨之旋轉。

## 負方向

使用面板各軸的 +/− 方向按鈕，或相應方向控制，向反方向擴展網格。當起點在佈局遠端，而你想讓網格向自己延伸時十分有用。

完整的輸送梯放置流程見[輸送梯網格](zh-Hant-Conveyor-Lift-Grids)。

## 選定形狀與特殊軸

選擇首端、高度和頂部方向後，即可重複 Mk.1–Mk.6 輸送梯。副本保留形狀和流向；每個副本都需要自己的有效原版附著點。原版柱子按其有效傾斜角複製和設定間距。管線和超疾管道壁掛架跟隨選定父項旋轉，包括垂直管路。箭頭和相對於玩家的控制使用相同坐標系；面板保留 X/Y/Z 欄位。

梁保留所選長度和模式，梯子保留原版節段間距，彈跳台保留所選發射角。標誌牌網格提供**自動／無**支架；可用普通微調定位。原版安裝與放置許可仍然適用。

## 大型網格

Smart! 為大規模縮放設計。大型預覽在支持時採用更輕量的表示；擴展網格時只添加新增部分，已有內容保持原位，不必重繪整個預覽。直接跳至超大網格時，會在片刻內逐步填充，而非一次顯示全部導致卡死。（超大型網格仍受遊戲引擎同時承載能力限制；接近限制時 Smart! 會警告。若單擊放置的資料量過大，Smart! 現在會顯示“放置規模過大”並拒絕，而非靜默失敗。預覽會保留，只需縮小一兩步、放置，再從那裡繼續。）

## 支持的建築

Smart! 最適合大小已知、放置行為正常的標準建築。某些特殊 Satisfactory 全息預覽更復雜，可能需要專門的 Smart! 支持。

桿架類建築也可縮放，包括輸送帶支架、管線支架和管線壁掛架；Smart! 會將其高度（以及管線支架頂部角度）套用到整排。縮放一排支架時，Smart! 還可建造其間的輸送帶或管線；見[自動連接](zh-Hant-Auto-Connect)。

Mk.1–Mk.3 單面和雙面牆面電接頭支持網格縮放，預設間隔為 1 m。其電力預覽遵守每一面接口的連接容量。

如果某建築縮放不正確，請先縮小規模測試，並在問題報告中註明建築名稱。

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
