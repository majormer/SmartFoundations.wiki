[English](Buildable-Gallery) · [Deutsch](de-Buildable-Gallery) · [Español](es-Buildable-Gallery) · [Français](fr-Buildable-Gallery) · [Italiano](it-Buildable-Gallery) · [日本語](ja-Buildable-Gallery) · [한국어](ko-Buildable-Gallery) · [Polski](pl-Buildable-Gallery) · [Português (Brasil)](pt-BR-Buildable-Gallery) · [Русский](ru-Buildable-Gallery) · [Türkçe](tr-Buildable-Gallery) · [简体中文](zh-Hans-Buildable-Gallery) · [繁體中文](zh-Hant-Buildable-Gallery) · [Български](bg-Buildable-Gallery) · [Magyar](hu-Buildable-Gallery) · [Norsk](no-Buildable-Gallery) · [Українська](uk-Buildable-Gallery) · [Tiếng Việt](vi-Buildable-Gallery) · [العربية](ar-Buildable-Gallery) · [فارسی](fa-Buildable-Gallery) · [ไทย](th-Buildable-Gallery)

> 共通のスクリーンショットには英語のインターフェースが表示されています。

# 建設可能物ギャラリー

これらの例は、配置または選択状態の挙動が異なるビルド可能物に焦点を当てています。同じコントロールを共有する通常の工場施設については、機械やティアごとに個別の例を示す必要はありません。対象範囲については[対応ビルド可能物](ja-Supported-Buildings)を、完全なワークフローについては[機能ギャラリー](ja-Feature-Gallery)を参照してください。

## コンベア・リフト

[コンベア・リフトのグリッド](ja-Conveyor-Lift-Grids)では、選択したバニラの**高さ**と方向が繰り返されます。

![コンベア・リフトはグリッド内で選択した**高さ**と方向を保持します。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-grid.png)

コンベア・リフトはグリッド内で選択した**高さ**と方向を保持します。

## 壁用支柱

バニラの壁用パイプライン支柱と壁用ハイパーチューブ支柱は45°の回転ステップを公開しています。それらのグリッドY軸は、垂直方向の配管を含む、選択した親の回転に従います。パネルの軸は絶対的なX/Y/Zのままです。プレイヤー基準のコントロールでは、ホイールとキーをこれらの軸にマッピングします。[コントロール](ja-Controls)と[自動接続](ja-Auto-Connect)を参照してください。

![45°に設定された壁用パイプライン支柱と、その向きに従う接続パイプ。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

45°に設定された壁用パイプライン支柱と、その向きに従う接続パイプ。

![45°に設定された壁用ハイパーチューブ支柱とその接続プレビュー。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

45°に設定された壁用ハイパーチューブ支柱とその接続プレビュー。

## 梁、はしご、ジャンプパッド

まずバニラの長さ、高さ、または発射角度を選択してください。コピーはその選択された状態を保持します。

![グリッド全体に繰り返される選択された梁の長さ。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/beam-length.png)

グリッド全体に繰り返される選択された梁の長さ。

![選択されたはしごの高さが繰り返され、コピーごとにリセットされるわけではありません。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/ladder-height.png)

選択されたはしごの高さが繰り返され、コピーごとにリセットされるわけではありません。

![ジャンプパッドのコピーは選択された発射角度を保持し、軌道プレビューは表示されたままです。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/jump-pad-angle.png)

ジャンプパッドのコピーは選択された発射角度を保持し、軌道プレビューは表示されたままです。

## 看板

両方の画像で、同じX/Z配列を正面から見ています。看板の支柱設定を変更すると、グリッドを変更せずに適用されるバニラの支柱が変わります。

![看板の支柱が「オート」に設定された、同じ平面X/Zの看板グリッド。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-auto.png)

看板の支柱が「オート」に設定された、同じ平面X/Zの看板グリッド。

![看板の支柱が「なし」に設定された、同じ看板グリッドと視点。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-none.png)

看板の支柱が「なし」に設定された、同じ看板グリッドと視点。

## バニラの柱

グリッドは選択されたバニラの柱フレームに従います。パネルの軸はビルド可能物のフレームです。ホイール/キーのフィードバックはこれと一致する必要があります。外部で傾けられたブループリントの内容は別のケースです。

![バニラの柱のコピーは選択された複合フレームを保持します。これは縦方向の傾斜があるという主張ではありません。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/native-pillar-frame.png)

バニラの柱のコピーは選択された複合フレームを保持します。これは縦方向の傾斜があるという主張ではありません。

## ファン、ベンチレーター、屋根の角

高い視点にすると、床のジオメトリと繰り返しが見えるようになります。バニラの設置制限は引き続き有効です。

![高い視点により、床に設置された4つのファンが見えます。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-grid.png)

高い視点により、床に設置された4つのファンが見えます。

![配置コントロールの横にある、上から見た4つのバニラのベンチレーター。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-grid.png)

配置コントロールの横にある、上から見た4つのバニラのベンチレーター。

![選択された標準形状で繰り返される内側屋根コーナー。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/roof-corners.png)

選択された標準形状で繰り返される内側屋根コーナー。

### 壁付けのファンと通風孔

まず有効な壁面への取り付け位置を選び、**K → スケーリング**またはホイール／テンキー操作でグリッドと間隔を調整します。HUD にも同じ個数と間隔が表示されます。

![壁に取り付けた2つのファン・大のプレビュー。Y方向の間隔を1 m追加しています。Smart! は選択した取り付け方向を繰り返します。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-wall-grid.png)

壁に取り付けた2つのファン・大のプレビュー。Y方向の間隔を1 m追加しています。Smart! は選択した取り付け方向を繰り返します。

![同じ1 mの間隔で壁に取り付けた、2つの通風孔・大のプレビュー。ゲーム本来の配置制限も適用されます。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-wall-grid.png)

同じ1 mの間隔で壁に取り付けた、2つの通風孔・大のプレビュー。ゲーム本来の配置制限も適用されます。

## 床穴

有効な土台の表面にコンベア・リフト用の床穴を配置し、**K → スケーリング**または通常のグリッド操作で繰り返します。配置先が見えるよう、上から穴を確認してください。繰り返すのは床穴のみで、穴を通る接続済みリフトは作成されません。

![土台の表面に繰り返し配置された、2つのコンベア・リフト用の床穴のプレビュー。HUD は2×1×1のグリッドを示しています。穴はまだ建設されていません。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/floor-hole-grid.png)

土台の表面に繰り返し配置された、2つのコンベア・リフト用の床穴のプレビュー。HUD は2×1×1のグリッドを示しています。穴はまだ建設されていません。

## 人員用エレベーター

Smart! は、選択した高さとフロアストップの配置を使用して新しいエレベーターアセンブリを繰り返すことができるため、各コピーを個別に設定する必要はありません。ゲームの通常コントロールを使用して、既存の Smart で構築されたシャフトを後で延長した場合、保存と読み込みの後でも、元の Smart 解体グループに保持されます。

フロアストップはアセンブリの一部であり、独立してスケーリングすることはできません。標準コントロールを使用してシャフトを延長してください。通常の設置ルール、材料コスト、電力要件が適用されます。

![2×1×1の人員用エレベーターのプレビューが、選択した高さ5 mの構成を繰り返します。スケーリングパネルでグリッドと間隔を調整します。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/elevator-selected-height.png)

2×1×1の人員用エレベーターのプレビューが、選択した高さ5 mの構成を繰り返します。スケーリングパネルでグリッドと間隔を調整します。

## 揚水ポンプ

水平スケーリング、拡張、復元については [揚水ポンプ](ja-Water-Extractors) を参照してください。すべての子要素は水深および地形チェックを通過する必要があります。コピーはキャプチャされた接続ジオメトリを保持します。

![水平方向の2台の揚水ポンプの Smart プレビューがスケーリングコントロールの横に表示され、垂直方向の繰り返しは無効になっています。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

この **2×1×1** プレビューは、実際の水中で2台の揚水ポンプを水平方向に繰り返します。両方の設置先は設置検証を通過しました。**グリッド Z** と **間隔 Z** は無効です。青いプレビューは未設置であり、パイプマニホールドは表示されません。この例では、電力のデイジーチェーン接続が有効になっています。

![水平方向に繰り返し配置した2台の揚水ポンプを、自動接続による短い分岐で1本の共通パイプラインにつないでいます。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

水平方向に繰り返し配置した2台の揚水ポンプを、自動接続による短い分岐で1本の共通パイプラインにつないでいます。

## FICSMAS

これらのファミリーには、通常の標準的な季節限定レシピが必要です。Smart はイベントを年間通して利用可能にするわけではありません。例では、キャンディケイン、リース、スノーメン、スノーディスペンサー、ジャイアントツリー、スノーキャノンが表示されています。選択された標準形状、材料コスト、設置制限は引き続き適用されます。

![季節限定のキャンディケインプレビュー。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/candy-canes.png)

季節限定のキャンディケインプレビュー。

![リングジオメトリが見えるように上から見たリースプレビュー。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/wreath-grid.png)

リングジオメトリが見えるように上から見たリースプレビュー。

![季節限定のスノーメンプレビュー。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snowmen.png)

季節限定のスノーメンプレビュー。

![季節限定のスノーディスペンサープレビューの俯瞰ビュー。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-dispenser-grid.png)

季節限定のスノーディスペンサープレビューの俯瞰ビュー。

![完全な標準的な季節限定ツリー。黄色は標準的なクリアランス警告であり、異なるツリーバリアントではありません。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/giant-tree.png)

完全な標準的な季節限定ツリー。黄色は標準的なクリアランス警告であり、異なるツリーバリアントではありません。

![季節限定のスノーキャノンプレビュー。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-cannons.png)

季節限定のスノーキャノンプレビュー。

---

_最終更新: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (リリースドラフト)_

---

<!-- localized-navigation -->

**Smart!**

[ホーム](ja-Home) · [クイックスタート](ja-Quick-Start) · [動画とチュートリアル](ja-Videos-and-Tutorials) · [操作](ja-Controls) · [コントローラー & Steam Deck](ja-Controller-and-Steam-Deck) · [Smart パネルと HUD](ja-Smart-Panel-and-HUD) · [FAQ](ja-FAQ) · [機能ギャラリー](ja-Feature-Gallery) · [建築可能物ギャラリー](ja-Buildable-Gallery)

**機能**

[Smart アシスタンス](ja-Smart-Assistance) · [グリッドスケーリング](ja-Grid-Scaling) · [変換](ja-Transforms) · [自動接続](ja-Auto-Connect) · [リフト支援付き自動接続](ja-Lift-Assisted-Auto-Connect) · [コンベア・リフトグリッド](ja-Conveyor-Lift-Grids) · [揚水ポンプ](ja-Water-Extractors) · [ブループリント](ja-Blueprints) · [拡張](ja-Extend) · [Smart ウォーク](ja-Smart-Walking) · [Smart 復元](ja-Smart-Restore) · [Smart アップグレード](ja-Smart-Upgrade) · [Smart 解体](ja-Smart-Dismantle) · [Smart Camera](ja-Smart-Camera) · [Mod作成者向けカメラ統合](ja-Smart-Camera-Integration)

**リファレンス**

[用語集](ja-Glossary) · [対応建物](ja-Supported-Buildings) · [設定リファレンス](ja-Settings-Reference) · [互換性とマルチプレイヤー](ja-Compatibility-and-Multiplayer) · [FAQ](ja-FAQ) · [履歴とクレジット](ja-History-and-Credits) · [開発支援](ja-Support-Development) · [トラブルシューティング](ja-Troubleshooting) · [スクリーンショットチェックリスト](ja-Screenshot-Checklist)
