[English](Smart-Camera) · [Deutsch](de-Smart-Camera) · [Español](es-Smart-Camera) · [Français](fr-Smart-Camera) · [Italiano](it-Smart-Camera) · [日本語](ja-Smart-Camera) · [한국어](ko-Smart-Camera) · [Polski](pl-Smart-Camera) · [Português (Brasil)](pt-BR-Smart-Camera) · [Русский](ru-Smart-Camera) · [Türkçe](tr-Smart-Camera) · [简体中文](zh-Hans-Smart-Camera) · [繁體中文](zh-Hant-Smart-Camera) · [Български](bg-Smart-Camera) · [Magyar](hu-Smart-Camera) · [Norsk](no-Smart-Camera) · [Українська](uk-Smart-Camera) · [Tiếng Việt](vi-Smart-Camera) · [العربية](ar-Smart-Camera) · [فارسی](fa-Smart-Camera) · [ไทย](th-Smart-Camera)

> 共用截圖顯示的是英文介面。

# Smart Camera 2.0 玩家指南

> **未發布草稿。**為協調發布的 Smart! 35.0.0 準備。此候選版本不相容 SMR 上的目前 Smart! 包。Smart Camera 可單獨運作；協調的 Smart! 版本為 35.0.0。

Smart Camera 在建造時提供額外視圖。沒有 Smart! 時跟隨普通全息預覽；相容 Smart! 啟用時接受 Smart 的網格／前沿取景，也允許其他模組提供獨立鏡頭視圖。它不會改變放置許可、資源成本或世界中的建築資料。

## 開始使用

1. 載入遊戲並用建造槍選擇普通建築。內置視圖會跟隨該全息預覽；輸送梯使用端點視圖。
2. 安裝並啟用相容 Smart! 後，Smart 提供其 build-preview 視圖。等效的預設／Smart 視圖不會重複出現。
3. 打開**模組 → Smart! Camera**配置內置視圖和已註冊鏡頭。其他模組在載入的世界中註冊後，其易讀名稱／鏡頭會自動出現；無需輸入 ID 或手動配置。
4. 若只想使用其他模組提供的鏡頭，請禁用**內置建造槍視圖**。已註冊視圖有各自的啟用控制。

### 關閉 Smart! 輔助時的內建視圖

![關閉 Smart! 建造輔助後，Smart Camera 的內建視圖仍跟隨單個大型風扇全像投影。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-built-in.png)

關閉 Smart! 建造輔助後，Smart Camera 的內建視圖仍跟隨單個大型風扇全像投影。

本例安裝了 Smart!，但關閉了目前工作階段的輔助功能。子母畫面由 Smart Camera 本身提供，而非 Smart! 的網格攝影機。關閉輔助後，請重新選擇建築。

## 控制

| 預設控制 | 操作 |
|---|---|
| `[` | 切換目前建造鏡頭角度，包括關閉 |
| 按住 `]` + 滑鼠滾輪 | 調整建造鏡頭距離；向上滾動拉近，向下滾動拉遠 |
| `F8` | 進入即時佈局編輯模式 |
| 拖動視口標題欄 | 移動該已註冊視口 |
| 拖動任意 L 形角點 | 調整該已註冊視口大小 |
| **完成／鎖定** | 儲存待提交佈局更改並返回建造 |

可在原版**選項 → 按鍵綁定 → Smart! Camera 控制**區域重新綁定三項 Camera 操作。它們不需要數字鍵盤。編輯模式之外，視口不攔截普通建造點擊。提供絕對鏡頭位姿的模組負責自己的瞄準控制；Camera 的建造角度／縮放鍵不會替代它們。

## 角度與輸送梯

建造模式包括**左前 45°、前方 45°、右前 45°、後方 45°、俯視、前方水平**以及僅輸送梯可用的**潛望鏡**；**關閉**隱藏建造視圖。潛望鏡從選定的輸送梯端點向外看，便於設定高度時檢查方向與對齊。普通非輸送梯預覽切換時會跳過此模式。建造鏡頭距離可調範圍為 5–50 m。

顯式角度覆蓋可替代自動輸送梯取景。若要還原自動行為且不丟失佈局，請在所有存檔角度選單選擇**使用模組取景和距離**，或對此存檔選擇**使用全域取景和距離**。只更改佈局會保留繼承的取景和距離。

## 移動與縮放視圖

視圖可見時按 **F8**。每個活動視口會顯示模組／鏡頭標題及四個角點手柄。拖到有助於建造的位置，松開完成預覽操作。鏡頭在世界中的位置、全息預覽的原版放置，與覆蓋層的螢幕矩形相互獨立。

![即時佈局標題欄與縮放手柄](https://raw.githubusercontent.com/majormer/SmartCamera/master/docs/images/2.0/edit-mode.png)

編輯器使用上次選擇的**所有存檔／此存檔**範圍，初始為所有存檔。可在編輯器內選擇範圍，或在 Camera 設定中選擇範圍後再進入**繼續遊戲後編輯視口佈局**。更改編輯器範圍會保留目前預覽。顯式的所有存檔編輯包含此存檔及該鏡頭已有的其他存檔配置。選中所有存檔時移動或縮放，會更新這些配置的位置和大小。亮度、啟用等其他設定保留各自數值。選擇此存檔則只修改目前世界佈局。按**完成／鎖定**儲存全部待提交編輯，或按**取消**／Escape 丟棄。安裝 Smart! 時，相同的完成／鎖定和取消也會完成其 HUD 外觀預覽；HUD 偏好仍跨存檔生效。再次按 F8 會儲存並退出。未啟用視圖保留在設定中，但必須有活動主體才會顯示在即時佈局編輯器中。

## 設定與持久儲存

已註冊鏡頭顯示**啟用**、**活動／未活動**、螢幕 X/Y、寬度／高度、縮放、更新頻率和亮度。適用的建造視圖還顯示角度和距離。數值即時套用並立即儲存；無需重新載入世界。

| 設定 | 含義與範圍 |
|---|---|
| 位置 X / Y | 從左上角起算的歸一化螢幕位置，0–1 |
| 寬度／高度 | 渲染目標尺寸，每軸 64–2048 像素 |
| 縮放 | 顯示縮放 0.1–2；實際螢幕大小為尺寸 × 縮放 |
| 更新頻率 | 每秒擷取 5–60 次；預設建議為 20 |
| 亮度 | −3 至 +3 EV；正值提亮畫面。如畫面泛白請降低。 |
| 建造視圖距離 | 使用方採用建造角度時為 500–5000 cm（5–50 m） |

先使用提供方建議，再只調整必要項。更高的解析度、更新頻率和更多活動視圖會增加渲染開銷。

**所有存檔**將編輯的欄位套用到全域以及該鏡頭已有的存檔覆蓋。例如，即便之前為目前世界儲存了佈局，在所有存檔下禁用鏡頭也會在目前世界禁用。更改亮度不會覆蓋儲存的視窗位置，更改位置也不會重新啟用已禁用鏡頭。**此存檔**只編輯目前原版存檔配置；其他存檔與全域數值不變。後續編輯使用明確選擇的範圍。偏好屬於本地安裝／玩家，並非同步給伺服器所有人的設定。存檔名稱不是身份鍵，不要通過重命名檔案管理 Camera 配置。

在所有存檔下選擇**使用模組建議**會重置該鏡頭在全部存檔中的完整配置，包括已儲存覆蓋。在此存檔下選擇**使用全域設定**僅移除此存檔的覆蓋。其他鏡頭不變。取景／距離繼承選項只重置這兩個控制，並保留佈局。舊數字配置在調整或重置前保留其顯式設定。

## 多模組

每個模組可用穩定的命名空間字串 ID 註冊多個鏡頭。即使視圖未啟用，易讀模組名和鏡頭名也保持可見。缺少主體、禁用視圖或打開原版選單可能使其不活動，但不會移除設定條目。

附帶的**太空電梯鏡頭**參考使用 `SpaceElevatorCamera:player-look`。其原點保持在原版太空電梯上方；玩家轉向會讓視圖旋轉 360°，上下看會改變俯仰。玩家移動不會平移它。沒有電梯就不會渲染參考視圖。這是獨立的使用方示例，並非 Camera 內置行為，也不依賴 Smart!。

![版面配置編輯器顯示兩個獨立視圖：Smart! 建造預覽與 Space Elevator Camera。標題列及角落的調整控點標明了正在編輯的視圖。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-multiple-views.png)

版面配置編輯器顯示兩個獨立視圖：Smart! 建造預覽與 Space Elevator Camera。標題列及角落的調整控點標明了正在編輯的視圖。

小型建造視圖將兩個風扇預覽保持在畫面內，而獨立的太空電梯視圖俯瞰世界的另一處。在編輯模式中分別移動及調整各視窗大小；點選**完成 / 鎖定**儲存所選配置。

## 選單、多人遊戲與故障排查

原版暫停／交互選單會隱藏畫面並暫停擷取。繼續遊戲後還原符合條件的視圖。編輯模式是特意保留的例外，便於調整即時矩形。

渲染在每個本地客戶端進行，包括單機和多人客戶端；專用伺服器不渲染這些視圖。按模組管理器要求使用匹配的已發布包。不安裝 Camera 或 Smart!，普通存檔仍可使用。

若沒有視圖，檢查載入世界的註冊列表、啟用狀態、內置開關、活動主體及角度（關閉會隱藏建造視圖）。若輸送梯取景與預期不同，還原取景／距離繼承。若使用方鏡頭消失，該模組可能已沒有有效主體。特定硬件啟動黑屏和舊的最新建築報告仍分別跟蹤；本指南不承諾已解決所有已報告的圖形／網路問題。

開發者請參閱[使用方 API 指南](zh-Hant-Smart-Camera-Integration)和[完整參考插件](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera)。

---

_最後更新：2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0（發布草稿）_

---

<!-- localized-navigation -->

**Smart!**

[首頁](zh-Hant-Home) · [快速入門](zh-Hant-Quick-Start) · [影片與教程](zh-Hant-Videos-and-Tutorials) · [控制](zh-Hant-Controls) · [手柄與 Steam Deck](zh-Hant-Controller-and-Steam-Deck) · [Smart 面板與 HUD](zh-Hant-Smart-Panel-and-HUD) · [常見問題](zh-Hant-FAQ) · [功能圖集](zh-Hant-Feature-Gallery) · [建築圖集](zh-Hant-Buildable-Gallery)

**功能**

[Smart 輔助](zh-Hant-Smart-Assistance) · [網格縮放](zh-Hant-Grid-Scaling) · [變換](zh-Hant-Transforms) · [自動連接](zh-Hant-Auto-Connect) · [輸送梯輔助自動連接](zh-Hant-Lift-Assisted-Auto-Connect) · [輸送梯網格](zh-Hant-Conveyor-Lift-Grids) · [抽水機](zh-Hant-Water-Extractors) · [藍圖](zh-Hant-Blueprints) · [延伸](zh-Hant-Extend) · [Smart 行走](zh-Hant-Smart-Walking) · [Smart 還原](zh-Hant-Smart-Restore) · [Smart 升級](zh-Hant-Smart-Upgrade) · [Smart 拆除](zh-Hant-Smart-Dismantle) · [Smart Camera](zh-Hant-Smart-Camera) · [面向模組作者的鏡頭集成](zh-Hant-Smart-Camera-Integration)

**參考**

[術語表](zh-Hant-Glossary) · [支持的建築](zh-Hant-Supported-Buildings) · [設定參考](zh-Hant-Settings-Reference) · [相容性與多人遊戲](zh-Hant-Compatibility-and-Multiplayer) · [常見問題](zh-Hant-FAQ) · [歷史與致謝](zh-Hant-History-and-Credits) · [支持開發](zh-Hant-Support-Development) · [故障排查](zh-Hant-Troubleshooting) · [截圖清單](zh-Hant-Screenshot-Checklist)
