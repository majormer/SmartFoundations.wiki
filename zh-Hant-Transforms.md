[English](Transforms) · [Deutsch](de-Transforms) · [Español](es-Transforms) · [Français](fr-Transforms) · [Italiano](it-Transforms) · [日本語](ja-Transforms) · [한국어](ko-Transforms) · [Polski](pl-Transforms) · [Português (Brasil)](pt-BR-Transforms) · [Русский](ru-Transforms) · [Türkçe](tr-Transforms) · [简体中文](zh-Hans-Transforms) · [繁體中文](zh-Hant-Transforms) · [Български](bg-Transforms) · [Magyar](hu-Transforms) · [Norsk](no-Transforms) · [Українська](uk-Transforms) · [Tiếng Việt](vi-Transforms) · [العربية](ar-Transforms) · [فارسی](fa-Transforms) · [ไทย](th-Transforms)

> 共用截圖顯示的是英文介面。

# 變換

變換改變縮放網格的形狀，讓普通行列或矩形具有間隙、高度變化、偏移或弧線。

![變換後網格旁的間距、臺階和交錯數值](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/transforms.png)

## 選擇變換調整方式

打開 **K → 縮放 → 放置**，在 Smart 面板直接輸入**間距（m）**、**臺階（m）**、**交錯（m）**和 **Z 交錯（m）**。下方**旋轉**行設定每個副本的角度及 X/Y 累積選擇器。即使啟用相對於玩家的控制，面板仍保持網格 X/Y/Z 軸。

也可使用下述修飾鍵配合滑鼠滾輪或數字鍵盤。調整時，運作時 HUD 顯示目前變換、目標軸和數值；它不是獨立數值輸入面板。關閉**立即套用放置**時，面板幾何編輯需等待**套用**。套用更新預覽；使用建造槍才進行建造。

## 間距

間距在每個副本之間增加額外距離。

適用於：

- 需要輸送帶空間的機器行列。
- 有意留縫的基板。
- 更整潔的生產佈局。

控制：

- 按住 `;`。
- 使用 `Num 8`、`Num 5` 或滑鼠滾輪。
- 按 `Num 0` 切換 X、Y 和 Z 間距。

## 臺階

臺階逐行或逐列抬高或降低高度。

適用於：

- 階梯狀基板佈局。
- 梯田式工廠。
- 斜坡與裝飾結構。

控制：

- 按住 `I`。
- 使用 `Num 8`、`Num 5` 或滑鼠滾輪。
- 按 `Num 0` 切換 X 和 Y 高度步進。

## 交錯

交錯使行或層產生偏移。

適用於：

- 具有斜向外觀的圖案。
- 錯位的機器行。
- 傾斜或成角度的多層佈局。

控制：

- 按住 `Y`。
- 使用 `Num 8`、`Num 5` 或滑鼠滾輪。
- 按 `Num 0` 在**堆疊**和**平面**交錯類別間切換；重新點按 `Y` 切換同類方向（`Num 9` / `Num 3` 可直接跳至堆疊或平面）。

## 旋轉

旋轉沿水平弧線放置副本，每個副本的偏航角比前一個再增加一點。

適用於：

- 彎曲牆壁。
- 圓形基板圖案。
- 裝飾弧線。

控制：

- 按住 `,`。
- 使用 `Num 8`、`Num 5` 或滑鼠滾輪設定每個副本的角度。
- 按 `Num 0`（或使用 **Smart! 面板旋轉行中的 X/Y 選擇器**），選擇旋轉沿哪個網格軸累積：
  - **X**（預設）——旋轉沿列累積，使**縱向延伸**形成彎曲。
  - **Y**——旋轉沿行累積，使**各行**繞垂直方向呈扇形展開。

網格旋轉生成水平偏航弧線，不提供垂直拱形工具。管線／超疾管道壁掛架的**牆面旋轉**是獨立的原版 45° 控制，旋轉支架本身，包括垂直管路。原版傾斜柱子重複時也保留選定父項坐標系。

---

_最後更新：2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0（發布草稿）_
