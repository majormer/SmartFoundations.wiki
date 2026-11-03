[English](Auto-Connect) · [Deutsch](de-Auto-Connect) · [Español](es-Auto-Connect) · [Français](fr-Auto-Connect) · [Italiano](it-Auto-Connect) · [日本語](ja-Auto-Connect) · [한국어](ko-Auto-Connect) · [Polski](pl-Auto-Connect) · [Português (Brasil)](pt-BR-Auto-Connect) · [Русский](ru-Auto-Connect) · [Türkçe](tr-Auto-Connect) · [简体中文](zh-Hans-Auto-Connect) · [繁體中文](zh-Hant-Auto-Connect) · [Български](bg-Auto-Connect) · [Magyar](hu-Auto-Connect) · [Norsk](no-Auto-Connect) · [Українська](uk-Auto-Connect) · [Tiếng Việt](vi-Auto-Connect) · [العربية](ar-Auto-Connect) · [فارسی](fa-Auto-Connect) · [ไทย](th-Auto-Connect)

> 共用截圖顯示的是英文介面。

# 自動連接

連接關系明確時，自動連接會嘗試為 Smart! 預覽生成輸送帶、管線、超疾管道和電線。

此功能刻意采取保守策略。如果 Smart! 無法確定連接是否有效，就會跳過該連接，以免建出混亂或損壞的佈局。

## 在哪裡修改連接

打開 **K → 縮放**，使用目前手持建築對應的**自動連接**區域。對於支持的物流建築，`U` 可打開連接設定。全域預設值位於**選項 → 模組設定 → Smart!**；目前預覽的選項位於面板中。連接偏好會即時更新，不受**立即套用放置**影響。

使用面板、滾輪或數字鍵盤調整網格；建造前在世界中檢查生成的連接和方向箭頭。HUD 顯示放置數值，並不提供另一個連接設定表單。預設按鍵及相對於玩家的控制方式請參閱[控制](zh-Hant-Controls)。

## 輸送帶自動連接

縮放以下建築時可使用輸送帶自動連接：

- 輸送帶分流器。
- 輸送帶匯流器。
- 輸送帶支架。
- 附近有輸入或輸出端口的機器行列。

Smart! 可預覽相容分配器之間，以及分配器與附近機器之間的輸送帶。

請參閱分步指南[輸送梯輔助自動連接](zh-Hant-Lift-Assisted-Auto-Connect)。

### 分流器分支

分流器或匯流器的分支必須面向其服務的機器連接點。Smart! 允許每個工廠僅有一個分支，且不會將兩個分支發送至機器排的同一側。相對的機器排可以使用相對的分支。這些規則同樣適用於 Smart、可程式化及優先級變體。如果目標端口朝向相反方向，請旋轉或重新定位分流器；未使用的端口朝向相反方向是正常的，本身不會產生警告。

### 輸送梯輔助機器連接

在面板或全域輸送帶自動連接設定中選擇**僅限輸送帶**（預設）、**分流器處的輸送梯**或**在建築處使用輸送梯**。輸送梯選項可處理高度差，同時讓平面輸送帶與機器接口保持齊平。使用交錯和 Z 軸縮放，在一排生產機旁按不同高度和距離放置輸送帶分流器或輸送帶匯流器。

Smart 重複使用現有的端口選擇規則，保留流向，並收取新輸送梯和輸送帶的材料。匹配的原版直接對接無需額外輸送帶，也不會收取對應材料。輸送梯不能繞過解鎖要求、原版附著規則或無效路線限制。

![建築側輸送梯：青色的輸送梯與輸送帶預覽將高處的分流器連接至現有製造機的輸入口。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

建築側輸送梯：青色的輸送梯與輸送帶預覽將高處的分流器連接至現有製造機的輸入口。

## 管線自動連接

縮放以下建築時可使用管線自動連接：

- 管線交叉接頭。
- 管線支架（地面和牆壁）。
- 液體機器。
- 流體緩衝槽。

管線端點相容時，Smart! 可預覽它們之間的管線連接。

**縮放管線支架會建成連續管路。**縮放一排管線支架或管線壁掛架時，Smart! 會在各副本之間鋪設相連的管線，就像縮放一排輸送帶支架會生成連續輸送帶一樣。液體可流經整條管路，各支架本身的吸附點仍保持空閒，方便手動連接管線。地面支架的高度和頂部角度會套用到整排，使傾斜管路保持一致。

生成的管線繼承相連源管線的塗裝。只有相連管線的塗裝一致時，管件才會繼承塗裝；將預覽移到沒有塗裝來源的連接處會還原原來的塗裝。

連接設定即時生效：修改管線等級、樣式或路由會立即刷新預覽。**立即套用放置**控制的是網格幾何形狀，而不是這些偏好。

![旋轉後的管線壁掛架網格及其連接管線預覽。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

旋轉後的管線壁掛架網格及其連接管線預覽。

### 管線接頭分支

管線接頭分支遵循相同的面向和機器側規則。T 型接頭和十字接頭端口在旋轉時保留其實際方向。Smart! 會跳過不適合的分支，同時保留有效的連接。路由長度和輸送帶坡度檢查使用適用的原生建造限制，而非通用的 25 公尺管線或 30 度輸送帶限制。

## 超疾管道自動連接

縮放以下建築時可使用超疾管道自動連接：

- 可疊式超疾管支架。
- 超疾管道壁掛架。

**縮放超疾管道支架會建成連續的超疾管道。**縮放一排可疊式超疾管支架時，Smart! 會在各副本之間鋪設相連的超疾管道，就像縮放一排輸送帶支架會生成輸送帶、縮放管線支架會生成管線一樣。管路遵循該行的間距和高度，能夠大幅爬升。各支架本身的吸附點保持空閒，方便手動連接超疾管道。

超疾管道自動連接具有獨立於管線的**啟用開關和路由模式**，可從 Smart 面板、建造中的自動連接設定（按住 `U`）或模組配置中設定。請參閱[設定參考](zh-Hant-Settings-Reference)。

## 旋轉後的壁架管路

管線和超疾管道壁掛架的子項完整跟隨父項旋轉。面板中的**牆面旋轉**提供原版的 **45° 步進**，包括垂直管路。它與使一串副本彎曲的網格旋轉不同。

在相對於建築的控制方式中，Y 軸沿旋轉後的牆面管路方向。在相對於玩家的控制方式中，垂直輸入沿支持方向中最接近垂直的方向：對於垂直牆面管路，**X+Z + 滾輪**縱向增加管路，**Z + 滾輪**則橫向增加。面板保留 X/Y/Z 列；可通過箭頭查看這些軸。輸送帶牆面接口保留原版朝向限制，使用輸送梯進行垂直運輸。

![超疾管壁掛架的複本保留所選角度，並顯示連接路線預覽。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

超疾管壁掛架的複本保留所選角度，並顯示連接路線預覽。

## 電力自動連接

縮放以下建築時可使用電力自動連接：

- 電線桿。
- 單面和雙面牆面電接頭，Mk.1–Mk.3。
- 一排用電機器。

Smart! 可將電線桿連接到附近電線桿，並根據設定和容量將機器連接到電線桿。自動模式可在水平和垂直接電樁網格間形成連續鏈。雙面接電樁分別計算每一面的可用接口，並可從任一面為附近未連接的建築供電。原版電線距離和隨解鎖變化的接口容量仍然適用。

## 缺少連接時

檢查以下事項：

- 已在 Smart 面板中啟用自動連接。
- 對應輸送帶、管線或電力等級已解鎖。
- 距離合理。
- 接口朝向相容。
- 電線桿仍有空閒連接槽。

有些佈局之後仍需要手動連接。這是正常現象。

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
