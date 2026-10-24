[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> 共通のスクリーンショットには英語のインターフェースが表示されています。

# グリッドスケーリング

グリッドスケーリングはSmart!の主要な機能です。これにより、1つのビルドガンプレビューを多数のビルダブルに変換できます。

以下のような場合に使用します：

- 大きな土台パッド。
- 機械の列。
- 貯蔵庫の壁。
- 繰り返される壁、スロープ、バリア、およびその他の単純なビルダブル。

![グリッド数と対応する土台プレビュー](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## 使用方法

1. ビルダブルを装備します。
2. 最初のビルダブルを配置したい場所を狙います。
3. プレビューが希望のレイアウトと一致するまで、X、Y、またはZを増やします。
4. 一度クリックしてグリッド全体を建設します。

Smart!は確定する前に完全なプレビューを表示します。コピーされたすべてのビルダブルは材料を消費します。

## パネル、ホイール、キーボードコントロール

- **パネル:** **K → スケーリング**を開き、X/Y/Zの**グリッド**数を入力し、各軸の方向ボタンを使用します。即時配置編集が無効な場合は、**適用**を押します。
- **マウスホイール:** Xには`X`、Yには`Z`、またはZには`X + Z`を押しながらスクロールします。
- **テンキー:** Xには`8/5`、Yには`6/4`、Zには`9/3`を使用します。

実行時HUDはグリッドとアクティブな調整を表示します。プレイヤー基準は、ワールドコントロールが方向を選択する方法を変更します。パネルはグリッドのX/Y/Zを保持します。[コントロール](ja-Controls)および[変換](ja-Transforms)を参照してください。

## X、Y、Zの理解

| 軸 | 平易な説明 |
|------|-------------------|
| X | 開始ビルダブルからの前後方向 |
| Y | 開始ビルダブルからの左右方向 |
| Z | 上下のレイヤー |

正確な方向はビルダブルの回転に従います。ホログラムを回転させると、グリッドも一緒に回転します。

## 負の値

パネルの軸ごとの+/−方向ボタン、または対応する方向コントロールを使用して、グリッドを反対方向に拡張します。これは、開始地点がレイアウトの遠い側にあり、グリッドが自分の方へ戻るように拡張したい場合に便利です。

リフト配置の完全なワークフローについては、[コンベア・リフトグリッド](ja-Conveyor-Lift-Grids)を参照してください。

## 選択された形状と特殊な軸

コンベア・リフト Mk.1～Mk.6は、最初の端、高さ、および上方向を選択した後に繰り返すことができます。コピーはリフトの形状と流れを保持し、それぞれに適切なバニラの接続が必要です。バニラの支柱は、コピーと間隔のために許容される傾斜を使用します。パイプラインおよびハイパーチューブ壁用支柱は、垂直な走行を含む、選択された親の回転に従います。矢印とプレイヤー基準のコントロールは同じフレームを使用し、パネルはX/Y/Zフィールドを保持します。

梁は選択された長さとモードを保持し、はしごはバニラのセグメント間隔を保持し、ジャンプパッドは選択された発射角度を保持します。サイングリッドは**オート / なし**のサポートを提供します。通常の微調整を使用して位置を決定してください。バニラのマウントおよび配置権限は引き続き適用されます。

## 大きなグリッド

Smart! は遠くまでスケールして設置できます。対応している場合、大きなプレビューは軽量な表示に切り替わり、グリッドを拡大すると新しい部分のみが追加されます。すでに配置したものはそのまま残り、プレビュー全体が再描画されることはありません。非常に大きなグリッドに一気にジャンプした場合、すべてが一度に表示されるのではなく、数秒かけて徐々に埋まっていきます。（極端に大きなグリッドは、ゲームエンジンが一度に処理できる量に制限されます。その限界に近づくと Smart! が警告を表示します。もし配置サイズが大きすぎてゲームが一度のクリックで受け入れられない場合、Smart! は「配置サイズが大きすぎます」というメッセージで拒否し、サイレントに失敗するのを防ぎます。プレビューは表示されたままなので、スケールを1〜2段階下げてから設置し、そこからグリッドを続けてください。）

## スケール対応の建築可能物

Smart! は、サイズが既知で通常の設置動作を行う標準的な建築可能物で最もよく機能します。一部の特殊な Satisfactory ホログラムは複雑であり、専用の Smart! サポートが必要になる場合があります。

ポール型の建築可能物もスケール可能です。コンベア・ポール、パイプライン支柱、壁用パイプライン支柱は、Smart! によって高さ（およびパイプライン支柱の上部角度）がライン全体にわたって適用されます。支柱のラインをスケールすると、Smart! はそれらの間のベルトやパイプの配管も構築できます。詳しくは [Auto-Connect](ja-Auto-Connect) を参照してください。

片側および両側の壁用電源差込口 Mk.1〜Mk.3 は、デフォルト間隔 1 m でグリッドスケールに対応しています。それらの電力プレビューは、各差込口面の接続容量を尊重します。

建築可能物が正しくスケールしない場合は、まず小さいサイズでテストし、その建築可能物の名前を Issue で報告してください。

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
