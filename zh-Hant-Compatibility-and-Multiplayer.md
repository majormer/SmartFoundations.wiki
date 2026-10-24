[English](Compatibility-and-Multiplayer) · [Deutsch](de-Compatibility-and-Multiplayer) · [Español](es-Compatibility-and-Multiplayer) · [Français](fr-Compatibility-and-Multiplayer) · [Italiano](it-Compatibility-and-Multiplayer) · [日本語](ja-Compatibility-and-Multiplayer) · [한국어](ko-Compatibility-and-Multiplayer) · [Polski](pl-Compatibility-and-Multiplayer) · [Português (Brasil)](pt-BR-Compatibility-and-Multiplayer) · [Русский](ru-Compatibility-and-Multiplayer) · [Türkçe](tr-Compatibility-and-Multiplayer) · [简体中文](zh-Hans-Compatibility-and-Multiplayer) · [繁體中文](zh-Hant-Compatibility-and-Multiplayer) · [Български](bg-Compatibility-and-Multiplayer) · [Magyar](hu-Compatibility-and-Multiplayer) · [Norsk](no-Compatibility-and-Multiplayer) · [Українська](uk-Compatibility-and-Multiplayer) · [Tiếng Việt](vi-Compatibility-and-Multiplayer) · [العربية](ar-Compatibility-and-Multiplayer) · [فارسی](fa-Compatibility-and-Multiplayer) · [ไทย](th-Compatibility-and-Multiplayer)

# 相容性與多人遊戲

Smart! 旨在與存檔友好相容。它放置普通的 Satisfactory 建築，並收取正常材料成本。

## 支持的遊戲版本

Smart! 35.0.0 面向 **Satisfactory 1.2.4 / CL 502094 或更新版本**以及 **SML 3.12.x**。安裝前請更新遊戲和模組載入器。不支持較舊的遊戲版本。

同時安裝 Smart Camera 2.0 與 Smart! 35.0 時，必須成對更新至相容版本。Camera 也可單獨使用；Smart 的建造工具不依賴 Camera。鏡頭偏好和 HUD 外觀屬於各個本地玩家，不會作用於伺服器上的所有人。

## 存檔安全

移除 Smart! 後，它放置的建築應當仍為普通 Satisfactory 建築。你將失去 Smart! 的便利工具，但工廠存檔應仍可載入。

## 其他模組

Smart! 最適合配合以下內容使用：

- 原版建築。
- 行為與普通 Satisfactory 建築相同的模組建築。
- 標準放置和全息預覽行為。

部分模組或特殊建築可能需要 Smart! 明確支持後才能正確縮放。

## 多人遊戲

Smart! 可在專用伺服器的多人遊戲中使用。所有 Smart! 功能——網格縮放、自動連接（輸送帶、管線和電力）、Smart 藍圖、延伸、Smart 升級、Smart 還原和 Smart 拆除——均可在客戶端使用，並按正常成本建造。Smart! 放置的一切都是標準且完整同步的遊戲建築：其他玩家能看到、使用和拆除它們，與手動建造的建築一樣。

- **專用伺服器：**同時支持 Windows 和 Linux。
- **Smart 藍圖大小上限：**伺服器上單次藍圖網格放置有上限（約數千座建築，或數百條連接輸送帶/管線，以先達到者為準）。超限時 Smart! 會拒絕放置，HUD 會提示分段建造，網格保持可編輯以便調整。安全建造資料量限制同樣適用於單人和監聽伺服器會話。關閉 [Smart 輔助](zh-Hant-Smart-Assistance)並重新選擇配方，即可正常放置大型原版藍圖。
- **大型網格漸進建造：**確認大型縮放建造後，會在後臺用短暫時間逐步完成，確保伺服器仍能響應且不會有人因建造而斷線。
- **伺服器管理員注意：**請在伺服器和所有客戶端安裝相同的 Smart! 版本。模組管理器會在更新時保持版本一致。
- **Smart Camera**（配套模組）也支持多人遊戲。

多人遊戲支持比單人遊戲更新，因此如果某項功能在多人會話中的表現與單人不同，那就是缺陷。請在 GitHub 或 Discord 報告，並說明建造內容以及你是主機還是客戶端。

每位玩家的會話輔助開關只影響自己的建造工具。遠程延伸/還原會將監聽伺服器主機的預覽和設定與客戶端操作分開處理。

## 仍在調查的已知報告

- 間歇性的雨水/拆除崩潰（[#514](https://github.com/majormer/SmartFoundations/issues/514)）；防護已有改進，但根本原因尚未解決。
通常不維護第三方建築的間距配置。手動設定相容的間距是一種變通辦法，並不代表承諾支持另一模組的全部建築。

報告這些問題時，請附上遊戲/Smart!/SML 版本、你是主機還是客戶端、佈局和設定、其他已安裝模組，以及可用時能夠復現問題的存檔或藍圖。

## 藍圖設計器

受支持的原版放置操作會保留設計器歸屬，使建築在儲存藍圖時被一同捕獲。Smart 不會取消原版設計器限制：原版中在此處無效的建築不會因 Smart 而變為有效。適用流程請參閱[支持的建築](zh-Hant-Supported-Buildings)。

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
