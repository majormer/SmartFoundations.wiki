[English](FAQ) · [Deutsch](de-FAQ) · [Español](es-FAQ) · [Français](fr-FAQ) · [Italiano](it-FAQ) · [日本語](ja-FAQ) · [한국어](ko-FAQ) · [Polski](pl-FAQ) · [Português (Brasil)](pt-BR-FAQ) · [Русский](ru-FAQ) · [Türkçe](tr-FAQ) · [简体中文](zh-Hans-FAQ) · [繁體中文](zh-Hant-FAQ) · [Български](bg-FAQ) · [Magyar](hu-FAQ) · [Norsk](no-FAQ) · [Українська](uk-FAQ) · [Tiếng Việt](vi-FAQ) · [العربية](ar-FAQ) · [فارسی](fa-FAQ) · [ไทย](th-FAQ)

# 常見問題

本常見問題依據目前 Smart! 行為及重建時期的常見 Discord 提問整理，起點是 2025 年 10 月 21 日面向 Satisfactory 1.1 的公開發布。

Smart! 分階段重建。如果你記得 2025 年末某功能缺失，它可能已經還原。

## Smart! 還原到舊版 Smart 了嗎？

是的。原始 Smart 功能集已還原，但在重建期間逐項回歸。之後的一些版本還加入了原始 Smart 從未有過的新功能。

這些功能並非直接照搬。每項回歸時都經過審查，針對目前 Satisfactory／Unreal 版本重建，並且經常得到改進。例如自動連接已不再只是還原舊的直線輸送帶行為：Smart! 現在生成正確的輸送帶樣條，自動連接系列還擴展到了管線和電力。

- 2025 年 10 月 21 日：Smart! 攜網格縮放、間距、臺階、交錯、HUD、箭頭和按鍵綁定支持回歸。
- 2025 年 11 月 18 日：輸送帶自動連接回歸。
- 2025 年 11 月 22–25 日：管線和電力自動連接相繼加入。
- 2025 年 12 月 13 日：延伸回歸。
- 2026 年 2 月 21 日：新增 Smart 升級和 Smart 拆除。
- 2026 年 2 月 23 日：新增縮放延伸，以原始 Smart 不支持的方式結合縮放與延伸。
- 2026 年 5 月 3 日：增強版 Smart 還原加入可分享預設和延伸拓撲還原。

如果舊評論稱“Smart 還沒有延伸”或“尚不支持管線”，請查看日期。重建期間的某個階段確實如此，但目前版本已經不同。

## 原始 Smart 還有功能未還原嗎？

沒有。就原始 Smart 功能集而言，目前 Smart! 已還原玩家熟悉的主要功能：縮放、變換、自動連接、延伸、還原式預設以及配套鏡頭支持。

最後一項大型功能——專用伺服器多人遊戲——已在 32.0.0 發布。

## Smart! 是作弊模組嗎？

不是。Smart! 使用普通 Satisfactory 建築和正常材料成本。

此模組旨在消除重複放置操作，而非繞過進度。它應只建造你可手動放置的內容，共享預設在導入或套用前會檢查你目前的解鎖狀態。

## 能從存檔中移除 Smart! 嗎？

Smart! 的設計會留下原版建築。工廠存檔不應依賴 Smart 專屬自訂建築才能載入。

更改任何模組配置前請先儲存。如果使用了 Smart Camera，需單獨移除該配套模組。

## Smart! 支持多人遊戲嗎？

支持。Smart! 可用於專用伺服器（Windows 和 Linux）的多人遊戲。縮放、自動連接、延伸、Smart 行走、Smart 升級、Smart 還原和 Smart 拆除等全部功能均可在客戶端使用，並按正常建造成本計費。Smart! 放置的所有內容都是標準同步建築，其他玩家可以看見、使用和拆除。

在伺服器和所有客戶端安裝相同的 Smart! 版本；模組管理器會保持版本匹配。多人遊戲支持比單人更新，因此如果會話中的行為與單人不同，請報告。參閱[相容性與多人遊戲](zh-Hant-Compatibility-and-Multiplayer)。

## Smart! 支持 Satisfactory 1.2 嗎？

Smart! 35.0.0 面向 Satisfactory 1.2.4 / CL 502094 或更新版本及 SML 3.12.x。不支持舊遊戲版本；請同時更新遊戲和模組。

## 更新至 1.2 後，為什麼專用伺服器不載入 Smart!？

從 Satisfactory 1.2 起，除 SML 外的每個模組都必須位於 `FactoryGame/Mods/GameFeatures/`，而非 1.1 使用的平鋪式 `FactoryGame/Mods/` 目錄。Satisfactory Mod Manager 在將模組更新至 1.2 時會自動移到新資料夾，但如果你手動部署專用伺服器（自行複製檔案，而非讓模組管理器管理伺服器），此移動不會自行發生。伺服器繼續在舊位置查找，導致模組無法載入，依賴它的配套模組（例如 Smart Camera）也會失敗。

解決方法：在伺服器上手動將 `Mods/SmartFoundations` 移到 `Mods/GameFeatures/SmartFoundations`（缺少 `GameFeatures` 資料夾時請創建），或讓模組管理器負責伺服器部署，這樣每次更新都會自動完成。

## 為什麼控制沒有反應？

先檢查簡單事項：

- 正在手持建造槍。
- 目前有活動的建築全息預覽。
- 控制仍綁定在選項 > 按鍵綁定 > “Smart! 模組控制”下。
- 沒有在搜索框或其他介面中輸入文字。
- 所選建築受你嘗試使用的 Smart 功能支持。

Smart! 還為許多操作顯示建造槍按鍵提示，這些提示會遵循目前按鍵綁定。

## 為什麼滾輪執行旋轉而不是縮放？

這是正常行為。除非 Smart 模式或修飾鍵處於活動狀態，否則 Smart! 會將滑鼠滾輪留給原版旋轉。

預設滑鼠滾輪修飾鍵：

- 按住 `X` 調整 X。
- 按住 `Z` 調整 Y。
- 按住 `X + Z` 調整 Z。
- 按住 `;` 調整間距。
- 按住 `I` 調整臺階。
- 按住 `Y` 調整交錯。
- 按住 `,` 調整旋轉。

若更喜歡可見控件，也可用 `K` 打開 Smart 面板。

## 為什麼 `K` 打開升級面板而不是 Smart 面板？

Smart! 使用 `K` 打開面板類控制，但具體面板取決於手持物品。

K 打開共用視窗，其任務隨手持建築變化。管線、輸送帶或電線預設可進入升級；輸送梯也支持縮放。鐵軌和車輛路徑預設進入行走。請使用可用標籤頁；不可用任務會說明所需條件。

電線桿和牆面電接頭會特意繼續打開 Smart 面板，以便縮放。要升級它們，請手持電線打開 Smart 升級，或使用面板掃描模式。

## 可以鎖定或微調 Smart 網格嗎？

可以。Smart! 相容 Satisfactory 原版鎖定與微調。鎖定父全息預覽（預設 `H`）並用方向鍵微調，整個 Smart 網格會跟隨父項移動，副本也會一起移動。鎖定時的原版懸浮同樣有效。（微調和懸浮是原版建造槍功能，並非 Smart! 功能；Smart! 只是讓網格跟隨已鎖定的父項。）

Smart! 還有**自動鎖定**設定，在修改網格後自動鎖定全息預覽，防止大預覽漂移。可用原版鎖定鍵解除。

## Infinite Nudge 問題是什麼？

**已在 v33.2.0 修復。**舊版 Smart! 與 Infinite Nudge 存在衝突：按住 Smart! 修飾鍵（X/Z）縮放網格時，可能同時旋轉全息預覽，因為 Infinite Nudge 把 Smart! 對建築的臨時鎖定理解為“可以滾輪旋轉”。自 v33.2.0 起，Smart! 只在實際管理建築時接管滾輪（按住修飾鍵，或自動鎖定固定縮放後的網格時）。自行鎖定的建築仍可像往常一樣使用 Infinite Nudge。

若使用 v33.2.0 或更新版本，安裝 Infinite Nudge 或其他建造槍模組後仍出現異常滾輪／旋轉行為，請報告；那是新的衝突，並非上述問題。

## 為什麼自動連接跳過輸送帶、管線或電力？

自動連接只會建造它判斷有效的連接。

跳過連接的常見原因：

- 全域或對應連接類型的自動連接已禁用。
- 雙擊 `Num 0` 觸發了本次會話禁用。
- 所選等級未解鎖、不可用或並非預期等級。
- 接口距離太遠。
- 角度不符合原版輸送帶、管線或電線放置規則。
- 電線桿沒有空閒連接槽。
- 建築的接口佈局尚不能被 Smart! 安全識別。

用相同部件試一個小型佈局。如果小佈局可行，問題通常是距離、角度、接口方向或電線桿容量。

## 為什麼延伸不啟動？

延伸需要有效來源及匹配的手持建築。

檢查以下事項：

- 已啟用延伸。
- 手持建築與瞄準建築為同一類型。
- 來源是生產建築或受支持的延伸目標。
- 來源佈局在延伸方向有足夠空間。
- 相連輸送帶、管線或電力部件構成 Smart! 可安全複製的佈局。
- 未通過雙擊 `Num 0` 臨時禁用自動連接和延伸。

一些部件在延伸推出後才獲得支持。例如電線桿、地板孔、牆洞、閥門和泵是在首個延伸版本之後改進的。

## 延伸可以縮放嗎？

可以。縮放延伸於 2026 年 2 月 23 日推出。

對有效來源啟用延伸，然後用 X/Y 縮放添加副本和行。Z 縮放添加垂直層，Z 間距設定樓層間隔。每層重複水平模組；Smart! 不會自動連接樓層間的輸送帶或管線。

## Smart! 能建造轉彎或爬坡的連續輸送帶和管線嗎？

可以。Smart 行走可鋪設一條轉彎、爬坡並通往目標的相連輸送帶或管線，而非直線均勻網格。

手持可疊式輸送帶支架（輸送帶）或可疊式管線支架（管線），按 `K` 打開 Smart 面板，再選**行走**標籤。用現有縮放控制使前端區段逐段前進，然後使用建造槍一次建成整條線路，按正常材料成本計費。

單人遊戲和專用伺服器客戶端均可使用。請參閱 [Smart 行走](zh-Hant-Smart-Walking)。

## 為什麼不支持採礦機或某些特殊建築？

Smart! 專注於能夠安全重複放置而不改變遊戲規則的內容。

採礦機等資源開采設施受到限制，因為其放置取決於世界中固定的資源節點。

抽水機支持水平縮放、延伸和還原，每個子項均需經過水深與地形驗證。垂直縮放仍禁用。採礦機可用 Smart 升級在其原版資源節點上升級。一些其他特殊建築因放置依賴吸附點、世界狀態或無法像普通工廠建築一樣安全複製的原版行為而受到限制。

## Smart 升級安全嗎？

Smart 升級為批量升級設計，但大型傳送網路十分復雜。

對於輸送帶和輸送梯，目前版本比早期 Smart 升級更謹慎地重建相連傳送線路。但進行超大規模升級前仍請存檔，並在升級完成後給遊戲一點處理時間。

診斷面板曾是早期版本用於修復損壞存檔的臨時工具，現在已不再提供。包含該工具的舊版 Smart! 不相容 Satisfactory 1.2。

如果發生崩潰或輸送帶停滯，請說明所用升級模式、網路大致規模、Smart! 版本，以及儲存／重新載入後問題是否仍存在。

## 什麼是 Smart 拆除？

Smart 拆除會將 Smart! 一起放置的建築組成一組，讓你像拆除已放置藍圖一樣一次拆除整組。

使用遊戲的藍圖拆除模式選擇並移除該組。

## Smart Camera 是 Smart! 的一部分嗎？

Smart Camera 是配套模組。

它提供用於精確建造的畫中畫建造鏡頭。Smart Camera 2.0.0 或更新版本支持獨立建造槍視角、多鏡頭視圖和即時佈局編輯。同時使用兩個模組時，請使用 Smart! 35.0.0 或更高版本及 Smart Camera 2.0.0 或更高版本。

Smart Camera 預設控制：

- `[` 切換鏡頭模式。
- 按住 `]` 並使用滑鼠滾輪縮放。
- `F8` 打開共用 HUD／鏡頭佈局編輯；完成／鎖定會儲存待提交的更改。

“所有存檔”的鏡頭編輯也會套用到該鏡頭已有的存檔覆寫設定；“此存檔”只影響目前世界。HUD 外觀始終全域作用於本地安裝。參閱 [Smart Camera](zh-Hant-Smart-Camera)。

## 缺陷報告應包含什麼？

請提供足夠細節，讓其他人能重現設定：

- Smart! 版本。
- SML 與遊戲版本。
- 單人、主機、客戶端或專用伺服器。
- 當時手持的確切建築。
- 涉及功能：縮放、自動連接、延伸、Smart 升級、還原或 Smart Camera。
- 相關時提供網格大小和間距。
- 截圖或短影片。
- 若有，提供崩潰報告或日誌。
- 是否安裝 Infinite Nudge、Infinite Zoop 或其他建造槍模組。

對於延伸或自動連接問題，請附上放置前來源佈局的截圖。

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
