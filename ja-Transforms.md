[English](Transforms) · [Deutsch](de-Transforms) · [Español](es-Transforms) · [Français](fr-Transforms) · [Italiano](it-Transforms) · [日本語](ja-Transforms) · [한국어](ko-Transforms) · [Polski](pl-Transforms) · [Português (Brasil)](pt-BR-Transforms) · [Русский](ru-Transforms) · [Türkçe](tr-Transforms) · [简体中文](zh-Hans-Transforms) · [繁體中文](zh-Hant-Transforms) · [Български](bg-Transforms) · [Magyar](hu-Transforms) · [Norsk](no-Transforms) · [Українська](uk-Transforms) · [Tiếng Việt](vi-Transforms) · [العربية](ar-Transforms) · [فارسی](fa-Transforms) · [ไทย](th-Transforms)

> 共通のスクリーンショットには英語のインターフェースが表示されています。

# 変換

変換は、スケーリングされたグリッドの形状を変更します。これらは、単純な行や矩形を、隙間、高さの変化、オフセット、または弧を持つものに変えるものです。

![変換されたグリッドの横にある間隔、ステップ、スタガーの値](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/transforms.png)

## 変換の調整方法を選択

**K → スケーリング → 配置**を開いて、Smartパネルで**間隔 (m)**、**ステップ (m)**、**スタガー (m)**、**Zスタガー (m)**を直接入力します。コピーごとの角度とそのX/Y進行セレクターには、下の**回転**行を使用してください。プレイヤー基準のコントロールが有効になっている場合でも、パネルはグリッドのX/Y/Z軸を保持します。

あるいは、以下で説明するマウスホイールまたはテンキーと修飾キーを使用してください。実行時HUDは、調整中にアクティブな変換、ターゲット軸、値を表示します。これは別の値入力パネルではありません。**配置を即時適用**がオフの場合、パネルのジオメトリ編集は**適用**を待ちます。適用するとプレビューが更新され、FICSITビルドガンで設置すると構築されます。

## 間隔

間隔は、各コピーの間に追加の距離を追加します。

以下のような場合に使用します：

- ベルトスペースが必要な機械の行。
- 意図的な隙間のある土台。
- よりクリーンなプロダクションレイアウト。

コントロール：

- `;`を押したままにします。
- `Num 8`、`Num 5`、またはマウスホイールを使用します。
- `Num 0`を押して、X、Y、Zの間隔を切り替えます。

## ステップ

ステップは、各行または列を持ち上げたり下げたりします。

以下のような場合に使用します：

- 階段状の土台レイアウト。
- 段差のある工場。
- スロープや装飾的な構造の作業。

コントロール：

- `I`を押したままにします。
- `Num 8`、`Num 5`、またはマウスホイールを使用します。
- `Num 0`を押して、XとYのステップを切り替えます。

## スタガー

スタガーは行またはレイヤーをオフセットします。

以下のような場合に使用します：

- 斜めに見えるパターン。
- 機械の行をオフセット。
- 傾斜または角度のある多層レイアウト。

コントロール：

- `Y` を長押し。
- `Num 8`、`Num 5`、またはマウスホイールを使用。
- `Num 0` を押して、**Stack** と **Flat** のスタガーファミリーを切り替えます。同じファミリー内で方向を切り替えるには 長押し中の `Y` を**押し直します**（`Num 9` / `Num 3` で Stack または Flat に直接ジャンプ）。

## 回転

回転は水平方向の弧に沿ってコピーを配置します。各コピーは前のコピーよりもわずかに多くヨー回転します。

以下のような場合に使用します：

- 曲線状の壁。
- 円形の基礎パターン。
- 装飾的な弧。

コントロール：

- `,` を長押し。
- `Num 8`、`Num 5`、またはマウスホイールを使用して、コピーごとの角度を設定します。
- `Num 0` を押す（または Smart! パネルの回転行にある **X/Y セレクター** を使用）して、回転がどのグリッド軸に沿って構築されるかを選択します：
  - **X**（デフォルト）— 回転は列に沿って蓄積されるため、**ルート**は拡張するにつれて曲がります。
  - **Y** — 回転は行に沿って蓄積されるため、代わりに**行**が垂直軸の周りに扇状に広がります。

グリッド回転は水平方向のヨーアークを作成します。垂直方向のアーチツールを追加するわけではありません。パイプライン/ハイパーチューブの壁用支柱に対する**壁の回転**は、支柱自体（垂直方向のルートを含む）を回転させる、別個の標準的な45°コントロールです。標準の傾斜柱も、繰り返される際に選択された親フレームを保持します。

---

_最終更新: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (リリースドラフト)_

---

<!-- localized-navigation -->

**Smart!**

[ホーム](ja-Home) · [クイックスタート](ja-Quick-Start) · [動画とチュートリアル](ja-Videos-and-Tutorials) · [操作](ja-Controls) · [コントローラー & Steam Deck](ja-Controller-and-Steam-Deck) · [Smart パネルと HUD](ja-Smart-Panel-and-HUD) · [FAQ](ja-FAQ) · [機能ギャラリー](ja-Feature-Gallery) · [建築可能物ギャラリー](ja-Buildable-Gallery)

**機能**

[Smart アシスタンス](ja-Smart-Assistance) · [グリッドスケーリング](ja-Grid-Scaling) · [変換](ja-Transforms) · [自動接続](ja-Auto-Connect) · [リフト支援付き自動接続](ja-Lift-Assisted-Auto-Connect) · [コンベア・リフトグリッド](ja-Conveyor-Lift-Grids) · [揚水ポンプ](ja-Water-Extractors) · [ブループリント](ja-Blueprints) · [拡張](ja-Extend) · [Smart ウォーク](ja-Smart-Walking) · [Smart 復元](ja-Smart-Restore) · [Smart アップグレード](ja-Smart-Upgrade) · [Smart 解体](ja-Smart-Dismantle) · [Smart Camera](ja-Smart-Camera) · [Mod作成者向けカメラ統合](ja-Smart-Camera-Integration)

**リファレンス**

[用語集](ja-Glossary) · [対応建物](ja-Supported-Buildings) · [設定リファレンス](ja-Settings-Reference) · [互換性とマルチプレイヤー](ja-Compatibility-and-Multiplayer) · [FAQ](ja-FAQ) · [履歴とクレジット](ja-History-and-Credits) · [開発支援](ja-Support-Development) · [トラブルシューティング](ja-Troubleshooting) · [スクリーンショットチェックリスト](ja-Screenshot-Checklist)
