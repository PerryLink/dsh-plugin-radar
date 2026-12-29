<!-- README:layout:v2 -->

# DSH Plugin Radar

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README-zh-TW.md">繁體中文</a> ·
  <a href="README-en.md">English</a> ·
  <a href="README-fr.md">Français</a> ·
  <a href="README-ru.md">Русский</a> ·
  <a href="README-es.md">Español</a> ·
  <a href="README-pt.md">Português</a> ·
  <a href="README-de.md">Deutsch</a> ·
  <strong>日本語</strong>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/banner-radar.jpg" width="720" alt="DSH Plugin Radar：プラグインエコシステムの発見・検証・追跡">
</p>

**DSH プラグインを発見し、互換性記録を確認し、エコシステムデータを自分のツールに組み込めます。**

DSH Plugin Radar はプラグイン候補を継続的に収集し、互換性記録を集約して、閲覧用カタログと機械可読データとして公開しています。プラグイン探しにも、独自のマーケットプレイス・ツール・コミュニティ一覧への連携にも使えます。

**[プラグインを閲覧](https://adamplatin123.github.io/dsh-plugin-radar/)** · **[データを連携](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md)** · **[プラグインを登録](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)**

## 目的別の入口

| やりたいこと | ここから開始 |
|---|---|
| 合うプラグインを探す | [Radar サイト](https://adamplatin123.github.io/dsh-plugin-radar/)（閲覧・絞り込み・ピックアップ・パック） |
| ピックアップとパックを見る | [ピックアップ・パック一覧](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/catalog-highlights.md)（人手キュレーション） |
| GitHub 上で全件を読む | [完全カタログ](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS-ALL.md)と[カテゴリ別カタログ](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/catalog/all) |
| 互換性データを自社ツールへ連携する | [データ API と仕様](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md) |
| プラグイン登録・記録修正を依頼する | [コミュニティ登録表](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)と [Issues](https://github.com/AdamPlatin123/dsh-plugin-radar/issues) |
| Radar の仕組みを理解・保守する | [公開エンジン](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/engine)と[アーキテクチャ解説](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) |

## データ状況

<!-- AUTO:summary:START -->

スナップショット：`20261105T070000Z` · 取得時刻：2026-11-05 15:00:02 UTC+8。この要約はマージ済みスナップショットの集約結果から自動生成されています。

| リポジトリ単位で重複排除済みのカタログ | 件数 |
|---|---:|
| 全件 | 13,663 |
| 利用可能 | 8,636 |
| 非互換 | 3,479 |
| 保留 | 1,482 |
| 未テスト | 66 |

4 区分の合計が全件数と一致します。リポジトリ消失や位置曖昧さなどの監視カウントはカタログ外として[データステータス API](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json) に記録されています。各レコードのバージョン別テスト証跡はまだ全面公開されていません。

<!-- AUTO:summary:END -->

## 互換性記録の読み方

公開カタログは複数回の履歴記録を統合しています。ステータスは絞り込みの目安であり、利用時は必ず各プラグインのインストール手順と最新バージョンを併せて確認してください。

| ステータス | 読み方 |
|---|---|
| 利用可能 | 統合記録に実行レベルの動作判定あり。具体的なバージョンや条件は対応するテスト証跡を確認 |
| 非互換 | 統合記録に実行レベルの失敗判定あり。作者の更新や環境変化で変わる可能性あり |
| 保留 | 確定判定に至っていない状態。テスト環境起因や記録競合の可能性あり |
| 未テスト | 実行レベルのテスト対象外 |

公開フラット一覧には各レコードの完全なプラグイン commit、テスト対象バージョン、日時、ログはまだ含まれていません。全体バージョン指標は個別証跡の代わりにはならず、過去の「利用可能」記録は最新 DSH での検証完了を意味しません。

まず元リポジトリのインストール・権限・アンインストール手順を読み、テスト環境で最小限の動作確認を行ってロールバック手順を確保してください。実行レベルの判定は完全な機能・性能・セキュリティ監査ではありません。

## 動作の仕組み

Radar は本番テスト記録、履歴ベースライン、コミュニティ登録を単一の集約モデルに統合し、カタログ・JSON API・Web サイトを生成します。人手ピックアップ、パック、補完メタデータが表示を補い、テスト未カバーのコミュニティ登録項目は「未テスト」としてカタログに入ります。

```mermaid
flowchart TB
    subgraph Production["本番パイプライン · Org リポジトリがスナップショット公開"]
        direction LR
        Discover["プラグイン候補を発見<br/>GitHub + npm"]
        Test["隔離インストールと検証<br/>テストエンジンは非公開"]
        Snapshot["ラウンド別判定スナップショット"]
        Discover --> Test --> Snapshot
    end

        History["本リポジトリのミラースナップショット<br/>履歴ベースライン"]
        Register["コミュニティ PR 登録"]
        Identity["リポジトリ紐付け・解決<br/>改名・リンク監査<br/>スター更新"]
        Canonical["公開集約エンジン<br/>正規化・重複排除<br/>競合調停"]
        History --> Canonical
        Register -->|"未カバー項目は未テスト扱い"| Canonical
        Identity --> Canonical

        Catalog["Markdown カタログ<br/>全件一覧<br/>カテゴリ別明細"]
        Export["公開 JSON<br/>4 区分統計<br/>明細突合"]
        Curated["表示補完<br/>ピックアップ・パック<br/>リポジトリメタデータ"]
        Bake["サイトデータ生成<br/>全件詳細<br/>既定で利用可能フィルタ"]
        Export --> Bake
        Curated --> Bake

    Production -->|"同期：Org → 本リポジトリ"| History
    Production ~~~ Register
    Production ~~~ Identity
    Canonical --> Catalog
    Canonical --> Export
    Canonical -->|"カテゴリと監視状態"| Bake
    Catalog --> Readers["プラグイン利用者<br/>コントリビュータ"]
    Bake -->|"Pages サイト"| Readers
    Catalog ~~~ Bake
    Bake ~~~ Consumers
    Export --> Consumers["プラグイン市場<br/>下流ツール"]

    classDef source fill:#eff6ff,stroke:#7aa7e3,color:#163a65
    classDef private fill:#fff3ed,stroke:#da916e,color:#743d24
    classDef core fill:#e8f8f8,stroke:#29a4aa,color:#12535b,stroke-width:2px
    classDef output fill:#f0f4ff,stroke:#879cda,color:#24396d
    classDef audience fill:#f5f6f8,stroke:#a3adbc,color:#334155
    class Discover,Snapshot,History,Register,Identity,Curated source
    class Test private
    class Canonical core
    class Catalog,Export,Bake output
    class Readers,Consumers audience
```

発見・集約・レンダリング・配信エンジンはオープンソースです。本番の実行レベルテストエンジンはまだ非公開のため、完全なテスト再現は本番側環境に依存します。

2 リポジトリの役割分担：[Org パイプラインリポジトリ](https://github.com/Zhidao-Lab-OSS/awesome-dsh-plugins) がスナップショットを生成し、[本リポジトリ](https://github.com/AdamPlatin123/dsh-plugin-radar) がコミュニティ登録・公開エンジン・データミラー・サイトを担います。

詳細資料：[概要とロードマップ](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/overview.md) · [アーキテクチャ](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) · [データ契約](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/data-contracts.md)

## エコシステムデータの連携

公開静的 JSON エンドポイントは API キー不要です。下流でのキャッシュ利用を推奨します（可用性は GitHub ホスティングに依存します）。

- [データステータス：スナップショット指標と統計](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json)
- [プラグイン明細：リポジトリ・判定・スター・説明](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json)

継続連携時の推奨事項：

- **一元キャッシュ**：バックグラウンドで最短 15 分間隔＋ランダムジッターで更新し、HTTP `ETag` の条件付きリクエストで重複ダウンロードを抑えます。
- **有限リトライ**：タイムアウトを設定し、一時的なネットワーク障害・レート制限・サーバーエラーにはバックオフ付きで最大 3 回まで再試行します。`Retry-After` が返ればそれに従います。
- **正常データの保持**：新しいデータの検証通過後にのみキャッシュを差し替え、更新失敗時は前回の正常データを維持しつつデータ日時と更新状態を表示します。
- **規模に応じた配信**：大規模利用時は自前キャッシュまたはミラー経由でユーザーリクエストに応答してください。

以下はタイムアウト付き単発取得の例です。常時稼働の連携では上記キャッシュ・フォールバックを実装してください。

```python
import json
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json"
with urlopen(url, timeout=20) as response:
    records = json.load(response)["plugins"]
verdict_by_repo = {record["repo"].lower(): record["verdict"] for record in records}
```

まず軽量なステータス API で更新を確認し、明細ファイルもスナップショット番号だけで未変更と決めつけず個別に条件検証してください。ファイル間の一貫性が必要な場合は、同一の完全な Git コミット SHA に固定して統計と明細を取得し、区分ごとに突合します。ミラーは遅延する可能性があるため、切替時はデータ日時を確認してください。

これらの対策は重複リクエストを減らし短時間障害の影響を和らげますが、すべての攻撃を防ぐものではありません。Radar サイトのデータはビルド時に同梱されるため、公開 JSON の一時停止は通常デプロイ済みサイトの閲覧には影響しません。

フィールド定義・キャッシュ・障害フォールバック・クレジット表記は[完全 API ドキュメント](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md)を参照してください。

## コントリビュートと保守

- **プラグイン登録**：公開リポジトリに `dsh-plugin` トピックを付けるか、[コミュニティ登録表](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)へ PR を送ってください。
- **判定の修正**：リポジトリ URL、プラグイン版、DSH 版、再現ログを添えて [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) を作成してください。
- **エンジンの保守**：[エンジン解説](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/engine/README.md)を参照してください。
- **カタログ・サイトの保守**：[分類ルール](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/CATALOGING.md)・[サイト解説](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/site.md)・[運用手順書](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/RUNBOOK.md)を参照してください。

## コミュニティ

[dshfind.com](https://dshfind.com) で DSH 学習資料・プラグイン市場・コミュニティ情報を提供しています。

作者・メンテナ・利用者は WeChat グループ「DSH-Plugins コミュニティ交流 3 群」に参加できます：

<a href="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png"><img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png" width="330" alt="DSH-Plugins コミュニティ交流 3 群 WeChat QR コード（2026-10-16 更新、2026-10-23 まで有効）"></a>

**2026-10-16** 更新。画像内に **2026-10-23 まで有効** と記載されています。期限切れの場合は管理者へ新コードを依頼してください。画像クリックで原寸表示されます。

## ライセンスと謝辞

コードとデータは [MIT ライセンス](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/LICENSE) で提供されます。データ引用時は DSH Plugin Radar と該当スナップショット番号の明記を推奨します。

本プロジェクトはコミュニティ運営であり DeepSeek 公式とは無関係です。記録や推薦は公式の保証を意味しません。プラグイン作者・コントリビュータ・DSH コミュニティの皆さまに感謝します。

DSH クローズドベータに参加し、フィードバック・実機テスト・不具合報告を共有してくれた仲間たちに特別な感謝を捧げます。

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/dsh-miji-heying.png" width="720" alt="DSH クローズドベータ参加メンバー集合写真（一部）">
</p>

*DSH クローズドベータ参加メンバー集合写真 · 一部の参加メンバーのみを含み、全コントリビュータ一覧ではありません。*

公開クレジットの追記や謝辞の修正をご希望の場合は、[Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) または PR でお知らせください。
