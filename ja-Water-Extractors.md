[English](Water-Extractors) · [Deutsch](de-Water-Extractors) · [Español](es-Water-Extractors) · [Français](fr-Water-Extractors) · [Italiano](it-Water-Extractors) · [日本語](ja-Water-Extractors) · [한국어](ko-Water-Extractors) · [Polski](pl-Water-Extractors) · [Português (Brasil)](pt-BR-Water-Extractors) · [Русский](ru-Water-Extractors) · [Türkçe](tr-Water-Extractors) · [简体中文](zh-Hans-Water-Extractors) · [繁體中文](zh-Hant-Water-Extractors) · [Български](bg-Water-Extractors) · [Magyar](hu-Water-Extractors) · [Norsk](no-Water-Extractors) · [Українська](uk-Water-Extractors) · [Tiếng Việt](vi-Water-Extractors) · [العربية](ar-Water-Extractors) · [فارسی](fa-Water-Extractors) · [ไทย](th-Water-Extractors)

> 共通のスクリーンショットには英語のインターフェースが表示されています。

# 揚水ポンプ

揚水ポンプは水平方向のSmartグリッド、拡張、復元をサポートします。それらの設置先は、有効な水設置場所のままにする必要があります。

## 行のスケーリングまたは拡張

揚水ポンプを選択し、水平レイアウトのためにX/Yグリッドカウントと間隔を使用します。拡張するには、対応する揚水ポンプを保持し、既存のものを狙い、建設する前にコピーされた揚水ポンプとサポートされるパイプ接続を確認してください。方向とキャプチャされたモジュールのコントロールについては[拡張](ja-Extend)を参照してください。

すべての子要素は、Smartスケーリングによって既に適用されている水深および地形チェックを使用します。最初の揚水ポンプが有効であっても、他の設置先が有効になるとは限りません。行を浅い水や地形に移動すると、無効になる可能性があります。

![水平方向の2台の揚水ポンプの Smart プレビューがスケーリングコントロールの横に表示され、垂直方向の繰り返しは無効になっています。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

この **2×1×1** プレビューは、実際の水中で2台の揚水ポンプを水平方向に繰り返します。両方の設置先は設置検証を通過しました。**グリッド Z** と **間隔 Z** は無効です。青いプレビューは未設置であり、パイプマニホールドは表示されません。この例では、電力のデイジーチェーン接続が有効になっています。

## 出力口を接続する

揚水ポンプのグリッドを水平に配置したら、出力口に合わせて同数のパイプラインジャンクションを一列に並べます。パイプ自動接続を有効にし、建設前に短い分岐と共通パイプラインを確認してください。経路全体が岸や岩と重ならないようにします。通常の配置ルールと資材コストが適用されます。

![水平方向に繰り返し配置した2台の揚水ポンプを、自動接続による短い分岐で1本の共通パイプラインにつないでいます。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

水平方向に繰り返し配置した2台の揚水ポンプを、自動接続による短い分岐で1本の共通パイプラインにつないでいます。

この例は接続済みの配置を示しています。揚水ポンプを動かすには電力を供給してください。

## コントロールの選択

水平グリッドの場合、**K → スケーリング**を開き、**グリッド X/Y**と**間隔 X/Y**を入力するか、[ホイールとテンキーのスケーリングコントロール](ja-Controls)を使用します。実行時HUDはグリッドとアクティブな間隔を報告し、ワールドプレビューはすべての揚水ポンプがどこに配置されるかを示します。垂直グリッドコントロールでは、別の水層は有効になりません。

「拡張」を使用するには、対応するレシピを装備した状態で既存の互換性のある揚水ポンプを狙い、パネルまたはワールドコントロールでキャプチャされた行を調整します。保存済みの「モジュール」の場合は、以下の「復元」ワークフローを使用してください。どの場合でも、FICSIT ビルドガンで設置する前に、各設置先とパイプの配線を必ず確認してください。

## 保存済みの配置を復元する

対応する「拡張」レイアウトを「モジュール」としてキャプチャし、**K → 復元 → モジュール → モジュールを読み込み** を使用して再度プレビューします。すべての設置先と総材料コストを再確認してください。「復元」では、水の配置が依然として検証されます。

揚水ポンプは水平のままです：垂直グリッドおよび垂直の「拡張」/「復元」レイヤーは対象外です。他の資源抽出機は、このサポートによるフリープレースメントのスケーリングの恩恵を受けません。代わりに、採鉱機は元の資源ノードで [Smart アップグレード](ja-Smart-Upgrade) を使用できます。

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
