[English](Compatibility-and-Multiplayer) · [Deutsch](de-Compatibility-and-Multiplayer) · [Español](es-Compatibility-and-Multiplayer) · [Français](fr-Compatibility-and-Multiplayer) · [Italiano](it-Compatibility-and-Multiplayer) · [日本語](ja-Compatibility-and-Multiplayer) · [한국어](ko-Compatibility-and-Multiplayer) · [Polski](pl-Compatibility-and-Multiplayer) · [Português (Brasil)](pt-BR-Compatibility-and-Multiplayer) · [Русский](ru-Compatibility-and-Multiplayer) · [Türkçe](tr-Compatibility-and-Multiplayer) · [简体中文](zh-Hans-Compatibility-and-Multiplayer) · [繁體中文](zh-Hant-Compatibility-and-Multiplayer) · [Български](bg-Compatibility-and-Multiplayer) · [Magyar](hu-Compatibility-and-Multiplayer) · [Norsk](no-Compatibility-and-Multiplayer) · [Українська](uk-Compatibility-and-Multiplayer) · [Tiếng Việt](vi-Compatibility-and-Multiplayer) · [العربية](ar-Compatibility-and-Multiplayer) · [فارسی](fa-Compatibility-and-Multiplayer) · [ไทย](th-Compatibility-and-Multiplayer)

# 互換性とマルチプレイヤー

Smart! はセーブデータに優しい設計です。通常の Satisfactory 建物を設置し、通常の材料コストを請求します。

## 対応ゲームバージョン

Smart! 35.0.0 は **Satisfactory 1.2.4 / CL 502094 以降** および **SML 3.12.x** を対象としています。インストール前にゲームとモッドローダーを更新してください。古いゲームビルドはサポートされていません。

両方がインストールされている場合、Smart Camera 2.0 と Smart! 35.0 は互換性のあるペアとして更新する必要があります。カメラは単独でも動作します。Smart の建築ツールはカメラを必要としません。カメラ設定と HUD の外観は、サーバー上の全員ではなく、各ローカルプレイヤーに属します。

## セーブデータの安全性

Smart! を削除した場合、設置された建物は通常の Satisfactory 建物として残るはずです。Smart! の便利なツールは失われますが、工場は引き続き読み込めるはずです。

## その他のモッド

Smart! は以下と最もよく動作します:

- 標準の建築可能物。
- 通常の Satisfactory 建築可能物のように動作するモッド化された建築可能物。
- 標準的な設置およびホログラムの動作。

一部のモッド化された、または特殊な建築可能物は、Smart! がそれらに対する明示的なサポートを持つまで正しくスケーリングされない場合があります。

## マルチプレイヤー

Smart! は専用サーバーでのマルチプレイヤーに対応しています。グリッドスケーリング、自動接続（ベルト、パイプ、電力）、Smart ブループリント、拡張、Smart アップグレード、Smart 復元、Smart 解体など、Smart! のすべての機能は、通常の建設コストでクライアントとしてプレイしている場合でも動作します。Smart! が設置するものはすべて、標準的で完全に同期されたゲーム内の建物です。他のプレイヤーもそれを見ることができ、使用でき、手動で建設したのと同じように解体できます。

- **専用サーバー:** Windows と Linux の両方がサポートされています。
- **Smart ブループリントのサイズ上限:** サーバー上の単一のブループリントグリッド配置には上限があります（数千個の建物、または数百個の接続ベルト/パイプのうち、先に達した方）。これを超えると Smart! は配置を拒否します。HUD はより小さなセクションで建設するよう指示し、グリッドは有効なままなので、そのようにできます。安全な建設ペイロード制限は、シングルプレイヤーおよびリスンサーバーセッションにも適用されます。[Smart アシスタンス](ja-Smart-Assistance) を無効にしてレシピを再選択すると、大きなバニラのブループリントを通常どおり配置できます。
- **大きなグリッドは段階的に建設されます:** 非常に大きなスケーリングされたビルドを確定すると、数瞬かけてバックグラウンドで建設が行われるため、サーバーは応答性を維持し、誰も切断されません。
- **サーバー管理者向け:** サーバーとすべてのクライアントに同じバージョンの Smart! をインストールしてください。Mod Manager は更新時にこれらを一致させます。
- **Smart Camera**（コンパニオンMOD）もマルチプレイヤーで動作します。

マルチプレイヤーはシングルプレイヤーよりも新しいため、マルチプレイヤーセッションでの挙動がシングルプレイヤーと異なる場合はバグです。GitHub または Discord で報告し、何を建設していたか、ホストまたはクライアントのどちらだったかを記載してください。

各プレイヤーのセッションアシスタント切り替えは、そのプレイヤー自身の建設ツールにのみ影響します。リモート拡張/復元では、リスンサーバーホストのプレビューと設定が、クライアントの操作から分離されたまま維持されます。

## 調査中の既知の報告

- 断続的な雨/解体時のクラッシュ ([#514](https://github.com/majormer/SmartFoundations/issues/514))。保護は改善されましたが、根本的な原因は未解決です。
サードパーティ製の建物間隔プロファイルは一般的に維持されていません。互換性のある手動間隔はワークアラウンドであり、他のMODの全建物セットに対するサポートを保証するものではありません。

これらを報告する際は、ゲーム/Smart!/SML のバージョン、ホストまたはクライアントのどちらであるか、レイアウトと設定、インストールされている他のMOD、そして可能であれば挙動を再現できるセーブデータまたはブループリントを含めてください。

## ブループリントデザイナー

サポートされているネイティブ配置は、ブループリント保存時にキャプチャされるようデザイナー所有権を保持します。Smart はネイティブのデザイナー制限を撤廃しません。バニラで無効な建物は、Smart を通じて有効になるわけではありません。適用可能なワークフローについては [サポートされる建物](ja-Supported-Buildings) を参照してください。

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
