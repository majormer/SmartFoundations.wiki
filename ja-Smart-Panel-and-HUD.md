[English](Smart-Panel-and-HUD) · [Deutsch](de-Smart-Panel-and-HUD) · [Español](es-Smart-Panel-and-HUD) · [Français](fr-Smart-Panel-and-HUD) · [Italiano](it-Smart-Panel-and-HUD) · [日本語](ja-Smart-Panel-and-HUD) · [한국어](ko-Smart-Panel-and-HUD) · [Polski](pl-Smart-Panel-and-HUD) · [Português (Brasil)](pt-BR-Smart-Panel-and-HUD) · [Русский](ru-Smart-Panel-and-HUD) · [Türkçe](tr-Smart-Panel-and-HUD) · [简体中文](zh-Hans-Smart-Panel-and-HUD) · [繁體中文](zh-Hant-Smart-Panel-and-HUD) · [Български](bg-Smart-Panel-and-HUD) · [Magyar](hu-Smart-Panel-and-HUD) · [Norsk](no-Smart-Panel-and-HUD) · [Українська](uk-Smart-Panel-and-HUD) · [Tiếng Việt](vi-Smart-Panel-and-HUD) · [العربية](ar-Smart-Panel-and-HUD) · [فارسی](fa-Smart-Panel-and-HUD) · [ไทย](th-Smart-Panel-and-HUD)

> 共通のスクリーンショットには英語のインターフェースが表示されています。

# Smart パネルと HUD

対応するビルダブルを選択した状態で **K** を押します。Smart のツールは、現在の建物に適用されるコントロールを含む単一のウィンドウを共有します。

![共有タブと整列された配置コントロール](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## タスクの選択

| タブ | 用途 |
|---|---|
| **スケーリング** | 選択中の建物を繰り返し、グリッド、間隔、ステップ、スタガー、回転を編集します |
| **拡張** | 既存の一致するファクトリモジュールを選択し、関連付けられた接続オブジェクトを確認して繰り返します |
| **ウォーク** | 接続されたルートを操縦するか、互換性のある既存のバスを再開します |
| **アップグレード** | 既存のインフラをスキャンし、ティアを選択して置換コストを確認します |
| **復元** | グリッドプリセットまたは保存されたモジュールを読み込み/保存します |

利用可能なタスクは、選択中の建物に基づきます。線路トラックと車両パスはウォークを直接開き、通常のスケーリングは提供しません。生のパイプレシピはアップグレードを開くことができます。パイプウォークを開始または再開するには、まず対応する**スタック可能なサポート**を装備してください。

アップグレードに切り替えると、アクティブなウォークが一時停止します。未構築のパスを破棄するタスクに切り替えると、確認を求められます。続行する前に警告を読んでください。拒否するとパスは保持されます。

## 配置とライブ設定

スケーリングはX/Y/Zを整列した列で保持します。これらのフィールドは、プレイヤー基準のコントロールが有効な場合でも建物相対のままです。色付きの矢印は実際の方向を示します。

**配置を即時適用**は配置ジオメトリを制御します。オフの場合、グリッドと変換を編集し、**適用**を押してワールドプレビューを更新します。適用は何も構築しません。閉じると未適用の配置編集は破棄されます。**リセット**は配置コントロールをリセットします。

接続設定、生産レシピ、および該当するネイティブ建物コントロールは**ライブ設定**です。例えば、パイプルーティングを変更するとプレビューが即座に再構築され、壁サポートの回転はサポート自体を変更します。これらは個別にラベル付けされており、配置の適用ボタンを待っていません。ビルドガンを発射する前に、プレビューと材料コストを確認してください。

## ヘルプとウィンドウ位置

建物やセクションラベルの横にある小さな **?** ボタンにマウスを合わせるとヘルプが表示されます。クリックして詳細を展開したままにし、再度クリックして折りたたみます。各タスクは独自のワークフローを説明します。

タイトルバーを左マウスボタンでドラッグするか、既存の右ボタンドラッグジェスチャーを使用します。手動で移動したパネルは、セーブデータ間で位置を記憶します。MOD設定には位置のリセットがあります。

## 建設中の HUD

HUDには、アクティブな値、色付きのグリッドカウント、関連する操作ヒントが表示されます。**コントロール: 建物基準**または**コントロール: プレイヤー基準**は、ホイールと方向キーの動作を示します。このラベルはコントロールを示しており、選択された視覚テーマを示すものではありません。

ウォーク中は、HUDにルートの種類と現在のセグメントが表示されます。ヒントは、前進、旋回、上昇などのルート操作に変わります。再割り当てされたコントロールはヒントに反映されます。

![単一の完了 / ロックアクションを備えた共有HUDとカメラエディタ](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/layout-editor.png)

## HUDの移動、サイズ変更、テーマ設定

デフォルトでは**F8**でレイアウトの**編集モード**に入り、またはMOD設定で**再開後にHUDレイアウトを編集**を選択します。HUDのタイトルバーをドラッグして移動し、サイズ変更ハンドルまたはScaleフィールドを使用してサイズを変更します。6つのテーマから選択できます。既存の多言語フォントファミリーは保持されます。

Smart Cameraがインストールされている場合、同じ編集セッションにカメラウィンドウが含まれます。**完了 / ロック**は、保留中のHUDとカメラレイアウトの編集を一緒に保存します。**キャンセル**またはEscapeキーで保留中の編集を破棄します。エディタを閉じると、通常の建物入力と通常のスケーリングHUDが戻ります。

HUDの外観とパネルの位置は、**インストール内のすべてのセーブデータに適用**されます。カメラエディタの「すべてのセーブデータ / このセーブデータ」セレクタは、カメラの設定にのみ適用されます。**HUDの外観をリセット**すると、HUDのデフォルトが復元されます。編集モード外では、HUDはロックされており、建物のクリックをインターセプトしません。

[コントロール](ja-Controls)、[Smart ウォーク](ja-Smart-Walking)、[Smart アップグレード](ja-Smart-Upgrade)、[Smart 復元](ja-Smart-Restore)、[Smart Camera](ja-Smart-Camera)を参照してください。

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
