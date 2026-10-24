[English](Settings-Reference) · [Deutsch](de-Settings-Reference) · [Español](es-Settings-Reference) · [Français](fr-Settings-Reference) · [Italiano](it-Settings-Reference) · [日本語](ja-Settings-Reference) · [한국어](ko-Settings-Reference) · [Polski](pl-Settings-Reference) · [Português (Brasil)](pt-BR-Settings-Reference) · [Русский](ru-Settings-Reference) · [Türkçe](tr-Settings-Reference) · [简体中文](zh-Hans-Settings-Reference) · [繁體中文](zh-Hant-Settings-Reference) · [Български](bg-Settings-Reference) · [Magyar](hu-Settings-Reference) · [Norsk](no-Settings-Reference) · [Українська](uk-Settings-Reference) · [Tiếng Việt](vi-Settings-Reference) · [العربية](ar-Settings-Reference) · [فارسی](fa-Settings-Reference) · [ไทย](th-Settings-Reference)

# 設定參考

本頁解釋 Smart! 各設定的用途。名稱在不同版本間可能略有差別。

從**主選單 → 模組 → Smart!** 查找。此處的更改會**跨存檔、跨會話保留**。（按鍵綁定單獨設定，見[控制](zh-Hant-Controls)。）

## 輸送帶自動連接

用這些設定控制輸送帶預覽。

- 啟用或禁用輸送帶自動連接。
- 包括輸送帶分流器和輸送帶匯流器等分配器式物流設施。
- 選擇主輸送帶等級。
- 選擇機器連接輸送帶等級。
- 選擇路由樣式：預設、弧形或直線。
- 選擇機器連接高度處理：**僅限輸送帶**、**分流器處的輸送梯**或**在建築處使用輸送梯**。預設為僅限輸送帶。
- 啟用堆疊式輸送帶支架行為。

## 管線自動連接

用這些設定控制管線預覽。

- 啟用或禁用管線自動連接。
- 選擇主管線等級。
- 選擇機器連接管線等級。
- 選擇路由樣式：自動、自動 2D、直線、弧形、面條或水平轉垂直。
- 可用時選擇管線指示器樣式。

連接偏好即時生效：等級、樣式和路由變更會立即刷新預覽。放置套用選項獨立控制網格幾何形狀。

## 超疾管道自動連接

超疾管道預覽的獨立開關，不受管線自動連接影響。

- **超疾管道自動連接**——啟用或禁用超疾管道自動連接。**預設開啟。**（於 33.1.0 加入。）
- 選擇超疾管道路由模式。

## 電力自動連接

用這些設定控制電線預覽。

- 啟用或禁用電力自動連接。
- 選擇連接模式。
- 設定連接範圍。
- 預留電線桿接口，避免 Smart! 占滿所有插槽。
- **縮放時電力鏈式連接**——解鎖升級版電力連接器後，沿 Smart X 軸縮放工廠或發電機時，直接將相鄰副本連接，而非逐個連接電線桿，無需單獨延伸即可匹配常見匯流佈局。Smart 面板可覆蓋目前建造設定，HUD 顯示實際選項。遵守各接口可用容量。**預設開啟。**（於 34.2.0 加入。）

## 藍圖自動連接

針對**自己的**藍圖縮放副本之間接縫的獨立開關，與上述輸送帶和管線自動連接獨立，因此關閉普通自動連接後，藍圖副本仍可互相連接。

- **藍圖接縫自動連接**——啟用或禁用縮放藍圖副本間的輸送帶、管線、超疾管道、鐵軌、有向車輛路徑及符合條件的電力連接。**預設開啟。**（於 34.2.0 加入。）

電力接縫連接還要求啟用**電力自動連接**。每條電線使用匹配且仍有容量的電線桿接口；內部電線和牆面電接頭的兩個表面分別計數。

## 藍圖預設間距

在**建築行為**下，**藍圖預設 X/Y/Z 間距（m）**決定新藍圖建造會話各軸的初始間隙。每軸預設 **1 m**，接受 **0–100 m**。零允許緊密平鋪；間隙過短可能沒有空間連接輸送帶或管線接縫。

面板間距覆蓋在目前藍圖會話中持續有效，包括重複放置。選擇另一藍圖或收起建造槍會以預設值開始新會話。符合條件的未連接輸送梯末端可用共用 Z 間距和原版允許的輸送帶坡度對齊堆疊副本。沒有這些末端時仍用預設 Z 間距。見[藍圖](zh-Hant-Blueprints)。設定即時讀取，無需重新載入世界。

## 自動連接行為

- **附近物流範圍**——自動連接時，輸送帶分流器、輸送帶匯流器、管線交叉接頭和管線地板孔尋找工廠端口的距離。降低可防止自動連接伸入相鄰工廠組。**預設 25 m**（先前的固定行為）。（於 34.2.0 加入。）

## 延伸

- 啟用或禁用延伸。
- 支持時啟用或禁用延伸中的電力複製。
- 沿線路在建築間鏈式連接電力（解鎖升級版電力連接器後）。
- 從沒有電線桿的來源開始新匯流佈局時鏈式連接電力。

## 縮放

- 網格改變時自動鎖定會在修改網格後鎖住全息預覽，防止大型預覽意外移動。**預設開啟**（自 32.1.2 起）；若希望預覽保持自由定位，可在此關閉。原版鎖定鍵可解除單次鎖定。
- **相對於玩家的控制**——使建造跟隨視線而非固定方位軸：滑鼠滾輪朝你面對的方向擴展，數字鍵盤成為方位控制（遠離／靠近、右／左、上／下）。適用於縮放、間距、臺階、交錯和旋轉。**預設關閉**；開啟前經典控制不變，Smart 面板始終保留固定 X/Y/Z。完整說明見[控制](zh-Hant-Controls)。（於 34.1.0 加入。）
- **點按切換變換模式**——點按變換鍵（間距、臺階、交錯、旋轉或工廠配方）開啟模式，再次點按關閉，點按另一鍵切換模式。面向手柄、Steam Deck 和無障礙配置：Steam Input 徑向／觸摸選單只能快速點按，無法保持按鍵。收起建造槍、切換建築或打開面板總會釋放模式。**預設關閉**；開啟前經典按住行為不變，關閉即刻還原。徑向選單設定見[手柄與 Steam Deck](zh-Hant-Controller-and-Steam-Deck)。（於 34.2.0 加入。）

## 滾輪步長

位於模組設定中的**建築行為**。指定每格滑鼠滾輪對網格變換的改變量。這四種步長由網格縮放、延伸、還原和 Smart 行走共用，因此這裡的調整會改變各處滾動建造的手感。（於 33.5.3 加入。）

- **間距步長**（m）——每格增加的間距米數（也用於延伸間距和行走區段前進量）。
- **臺階步長**（m）——每格增加的高度偏移米數（也用於行走區段抬升量）。
- **交錯步長**（m）——每格增加的交錯米數（也用於行走區段偏移量）。
- **旋轉步長**（度）——每格增加的旋轉角度（也用於行走區段轉彎）。

預設為 0.5 m 和 5°。距離步長接受 0.1–8 m；旋轉接受 0.5–90°。

## Smart 面板

- **立即套用放置**控制網格／變換幾何形狀。關閉時，套用才會更新預覽；關閉面板丟棄未套用的放置修改。
- **立即套用區段編輯**是對應的行走幾何控制。
- 連接偏好、配方和適用的原版建築控制仍即時生效，並單獨標註。
- 手動移動後的面板會跨存檔記住位置；可用位置重置還原。

## Smart 升級

- **保留拆除組**預設開啟。受支持的替換保留原有組；關閉後跳過 Smart 的歸屬轉移，不會剝離原版成員關系。

## HUD

- 顯示或隱藏 HUD。
- 更改 HUD 縮放。
- 更改 HUD 位置。
- 選擇六種 HUD 主題之一。
- 進入**繼續遊戲後編輯 HUD 佈局**，隨後移動／調整大小、預覽、儲存或取消。
- **重置 HUD 外觀**還原預設。HUD 外觀和面板位置在本地適用於所有存檔；Camera 範圍不影響它們。

## Smart Camera 2.0 範圍

在**模組 → Smart! Camera** 中，視圖自動顯示在提供它們的模組和鏡頭名稱下，包括未啟用的視圖。內置建造槍視圖有獨立啟用控制。各視圖位置採用 0–1 歸一化坐標，每軸解析度為 64–2048 像素，縮放為 0.1–2，擷取頻率為每秒 5–60 次，亮度為 −3 至 +3 EV。適用的建造鏡頭距離為 5–50 m。鏡頭設定立即生效；被選單隱藏的視圖在繼續遊戲時更新。**所有存檔**只更新該鏡頭全域和現有已存配置中的所編輯欄位，包括目前世界。**此存檔**只修改目前原版存檔配置。無關欄位和其他鏡頭保持不變。

在所有存檔中選擇**使用模組建議**會跨存檔重置該鏡頭。在此存檔中選擇**使用全域設定**只移除目前覆蓋。取景／距離重置僅修改這兩個欄位。佈局編輯會預覽到共用的**完成／鎖定**；取消會丟棄未提交佈局／HUD 更改。見 [Smart Camera](zh-Hant-Smart-Camera)。

## 箭頭

- 顯示或隱藏方向箭頭。
- 啟用環繞動畫。
- 顯示或隱藏 X/Y/Z 標籤。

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
