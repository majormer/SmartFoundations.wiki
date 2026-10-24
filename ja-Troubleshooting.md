[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# トラブルシューティング

Discordやリリース履歴からの一般的な質問については、[FAQ](ja-FAQ)を参照してください。

## Smart! のコントロールが機能しない

確認事項:

- ビルドガンを装備しています。
- 有効なビルダブルのホログラムがあります。
- Smart! のコントロールは、オプション > キーバインド > "Smart! Mod Controls" 内でバインドされています。
- 検索ボックスや他のUIに入力していません。
- Smart! モッドが有効になっています。

デフォルトのパネルキー：`K`。

## マウスホイールがスケーリングではなく回転する

Smart モードがアクティブでない場合、これは想定内の動作です。Smart! は、Smart の修飾キーまたはモードキーを長押ししていない限り、マウスホイールをバニラの回転に任せます。

マウスホイールでスケーリングするには：

- X軸の場合は `X` を長押し。
- Y軸の場合は `Z` を長押し。
- Z軸の場合は `X + Z` を長押し。

マウスホイールでトランスフォームを調整するには：

- 間隔（Spacing）の場合は `;` を長押し。
- ステップ（Steps）の場合は `I` を長押し。
- スタガー（Stagger）の場合は `Y` を長押し。
- 回転（Rotation）の場合は `,` を長押し。

## 自動接続が何かをスキップした

自動接続は、安全に接続できない場合に接続をスキップします。

これが発生すると、エイム中に Smart! HUD に短い要約が表示されます。例えば、*"2つのベルト接続がスキップされました：急勾配すぎます"* などです。これにより、何かが接続されなかったこととその理由を確認できます。一部の自動接続パスでは無効な接続を省略しますが、完全な検証済みルートを必要とするワークフローでは、配置全体がブロックされる場合があります。現在のプレビューメッセージと**材料コスト**を確認してください。

ベルトとパイプは、ゲーム自体が手動で配置を許可する場所ならどこでも接続できます。そのため、「急勾配すぎます」や「無効な形状」というエラーは、コンベアやパイプが実際にルート設定できない場合のみに表示されます。コネクタの角度が不自然なだけではありません。接続がスキップされた場合、通常は同じ手動のベルトやパイプも構築できないことを意味します。

一般的な理由：

- 自動接続が無効になっています。
- ティア設定が正しくありません。
- コネクタが**遠すぎます**。
- ベルトが構築するには**急勾配すぎます**（ゲーム自体がコンベアを拒否します）。
- ベルトの形状が**無効です**（ルート設定されたカーブを構築できません）。
- コネクタの方向が互換性がありません。
- ディストリビューター間の**レーン**を完了できませんでした。
- 電柱に空き接続スロットがありません。

接続が急勾配または遠すぎるためにスキップされた場合、グリッドを建物から少し離すか、レベル間の高さオフセットを減らすと、通常は範囲内に入ります。プレビューを混乱させている部分を確認するために、より小さいテストレイアウトを配置してみてください。

## 拡張（Extend）が開始されない

確認事項:

- 拡張（Extend）が有効になっています。
- 既存のソース建物をエイムしています。
- 一致するビルダブルを装備しています。
- Smart! が拡張しようとしている方向にスペースがあります。
- セッション中に Smart の自動接続と拡張を無効にするために、`Num 0` を**2回押していません**。

## Smart のアップグレードが固まったように感じたり、リスクが高い

大規模なベルトやリフトのアップグレードの場合は、アップグレード完了後に少し待ってください。コンベアネットワークが安定するのに時間がかかることがあります。

非常に大規模なアップグレード後も診断結果が依然として悪い場合は、さらなる修復アクションを試す前に、保存してリロードしてください。

## パイプやベルトを装備している間はウォークが利用できない

パネルを閉じ、一致する**スタック可能なサポート**を装備し、開いている既存の終端をエイムしてから、**K → ウォーク** を再度開いてください。再開サマリーを確認してください。最初に新しい開始サポートを配置しないでください。壁/床の接続、曖昧な終端、または占有されている終端では、再開されたバスを開始できません。[Smart ウォーク](ja-Smart-Walking)を参照してください。

## カメラが有効になっているか、レイアウトが変更されていないように見える

ネイティブメニューではカメラ画像が非表示になります。有効化を変更した後に再開してください。Camera 2.0では、明示的な**すべてのセーブデータ**編集により、現在のワールドの保存済みオーバーライドが含まれます。ローカルな例外には**このセーブデータ**を選択してください。メニュー設定は即座に保存されますが、ドラッグによるレイアウト/HUDの変更には**完了 / ロック**が必要です。共有のキャンセルアクションにより、保留中のレイアウト編集が破棄されます。これらの設定にはワールドの再読み込みは不要です。

## 問題の報告

問題を報告する際は、以下を含めてください：

- 何を建設しようとしていたか。
- 建設物の名前。
- グリッドサイズ。
- どのSmart機能が有効だったか。
- 自動接続または拡張が関与していたか。
- シングルプレイヤーかマルチプレイヤーか。
- マルチプレイヤーの場合、ホストかクライアントか。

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
