[English](Lift-Assisted-Auto-Connect) · [Deutsch](de-Lift-Assisted-Auto-Connect) · [Español](es-Lift-Assisted-Auto-Connect) · [Français](fr-Lift-Assisted-Auto-Connect) · [Italiano](it-Lift-Assisted-Auto-Connect) · [日本語](ja-Lift-Assisted-Auto-Connect) · [한국어](ko-Lift-Assisted-Auto-Connect) · [Polski](pl-Lift-Assisted-Auto-Connect) · [Português (Brasil)](pt-BR-Lift-Assisted-Auto-Connect) · [Русский](ru-Lift-Assisted-Auto-Connect) · [Türkçe](tr-Lift-Assisted-Auto-Connect) · [简体中文](zh-Hans-Lift-Assisted-Auto-Connect) · [繁體中文](zh-Hant-Lift-Assisted-Auto-Connect) · [Български](bg-Lift-Assisted-Auto-Connect) · [Magyar](hu-Lift-Assisted-Auto-Connect) · [Norsk](no-Lift-Assisted-Auto-Connect) · [Українська](uk-Lift-Assisted-Auto-Connect) · [Tiếng Việt](vi-Lift-Assisted-Auto-Connect) · [العربية](ar-Lift-Assisted-Auto-Connect) · [فارسی](fa-Lift-Assisted-Auto-Connect) · [ไทย](th-Lift-Assisted-Auto-Connect)

> 共通のスクリーンショットには英語のインターフェースが表示されています。

# リフト支援付き自動接続

コンベア分岐機またはコンベア合流機が機械接続の上下にある場合は、リフトを使用します。Smart はリフトで高さの差を処理し、機械接続ベルトのレベルを維持します。

| ファクトリ接続オプション | 結果 |
|---|---|
| **ベルトのみ** | 通常のベルトルーティング; デフォルト |
| **ディストリビューターでのリフト** | コンベア分岐機/合流機の横にリフト、機械への平らなベルト |
| **建物でリフト** | 建物の横にリフト、ディストリビューターからの平らなベルト |

## 例: 製造機の入力ライン

1. 製造機の行を配置し、互換性のあるコンベア分岐機を選択します。
2. **K → スケーリング** を開き、ベルト自動接続を有効にします。
3. **ファクトリ接続** で、リフトの位置を選択します。
4. グリッド数、間隔、スタガー、Zスケーリングを使用して、ディストリビューターを希望の入力高さと距離に配置します。
5. 建設前に、各リフト、平らなベルト、フロー矢印、および完全な材料コストを確認します。

同じ選択肢は、互換性のあるコンベア合流機/出力レイアウトにも適用されます。既存のポート選択ルールが、どのポートが対象となるかを決定します。リフトの位置を選択しても、近くのすべての機械ポートへの接続が要求されるわけではありません。

一致するネイティブの直接ドックは、不要なベルトとそのコストを省略します。それ以外の場合は、新しいベルトとリフトのコストを支払います。アンロック、アタッチメントルール、ネイティブ形状の制限、利用可能なリソースは依然として適用されます。安全に構築できないルートは、これらのルールをバイパスする許可ではありません。

グローバルデフォルトはベルト自動接続の下にあります。現在のビルドの接続オプションはパネルでライブ表示されます。[自動接続](ja-Auto-Connect)、[設定リファレンス](ja-Settings-Reference)、および [コンベア・リフト グリッド](ja-Conveyor-Lift-Grids) を参照してください。

## コントロールとフィードバック

リフトの位置の選択は、パネルまたはMOD設定のオプションであり、ホイールモードではありません。現在のプレビューには **K → スケーリング → ファクトリ接続** を使用するか、デフォルトにはMOD設定のベルト自動接続を使用します。ディストリビューターグリッドは、パネルまたはホイール/テンキーの [スケーリング](ja-Grid-Scaling) および [変換](ja-Transforms) コントロールを使用して配置します。互換性のあるディストリビューターでは `U` で接続設定が開きます。

HUD はグリッドと変換の値を報告します。ワールドプレビューは、提案されたベルト、リフト、フロー矢印を表示する必要があります。完全なコストは建設前に表示されます。浮遊しているコンベア分岐機のプレビューだけで有効なリフトルートを推測しないでください。

## リフトの位置を比較する

同じ角度からの側面図で、同じ2台の製作機と高い位置の分岐機グリッドを示しています。シアン色の部分が接続予定のプレビューで、機械は建設済みです。

![建物側リフト：製作機の入力横に縦方向のリフトがあり、高い位置の分岐機から水平ベルトが延びています。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

**建物側リフト：** リフトは製作機の入力の横に配置されます。水平ベルトが、高い位置の分岐機からリフト上端まで延びます。

![分配器側リフト：分岐機の下に縦方向のリフトがあり、低い位置の水平ベルトが製作機の入力へ延びています。](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-distributor-side.png)

**分配器側リフト：** リフトは分岐機の下に配置されます。機械につながる水平ベルトは、低い位置の入力と同じ高さを通ります。これらは未建設のプレビューです。建設前に必要な資材の総量を確認してください。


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
