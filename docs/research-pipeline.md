# リサーチパイプライン — クラウド LLM ↔ Claude Code

Phase 2／Phase 3 の Deep Research は **クラウド側 LLM**（例：claude.ai）に委譲し、
その結果を **Claude Code** がローカルで読みに行って Phase 4 以降に統合する。
この往復を再現性ある形で回すための参考実装。

判断記録は [`decisions/0005-research-knowledge-pipeline.md`](../decisions/0005-research-knowledge-pipeline.md)。

## いつ読むか

- Phase 2／3 の前に **1 回**：パイプラインのセットアップが必要
- Phase 4 以降で claude.ai 側の出力を引きたくなったとき：参照先が分からなくなったら戻る

セットアップを省略してもフレームワーク自体は動く（手作業コピペで Phase 2/3 の成果を流し込めば良い）。
ただし扱うリサーチ量が増えると、後述する破綻が起きる。

## 全体像

```
┌─────────────────────┐    Deep Research の生成・書き込み
│   クラウド LLM       │ ──────────────────────────────┐
│  （例: claude.ai）   │                                │
└─────────────────────┘                                ↓
                                          ┌──────────────────────────┐
                                          │  クラウドストレージ      │
                                          │  （例: Google Drive）    │
                                          │                          │
                                          │  ConferenceVault/        │
                                          │  ├── 00-inbox/  ← raw    │
                                          │  ├── 01-research/        │
                                          │  │   ├── people/         │
                                          │  │   ├── companies/      │
                                          │  │   ├── themes/         │
                                          │  │   └── venues/         │
                                          │  └── Memory.md           │
                                          └──────────┬───────────────┘
                                                     │ ローカル同期
                                                     ↓
                                          ┌──────────────────────────┐
                                          │  ローカルファイル        │
                                          │  （Drive クライアント等）│
                                          └──────────┬───────────────┘
                                                     │ filesystem 系 MCP
                                                     ↓
                                          ┌──────────────────────────┐
                                          │  Claude Code             │
                                          │  （ローカル分析・統合）  │
                                          └──────────────────────────┘
```

要素はすべて差し替え可能。重要なのは **「クラウド LLM が書き込めて、ローカル Claude Code が
ファイルとして読める」共有レイヤを 1 枚挟む** こと。

## 構成要素

### 1. クラウド LLM（書き手）

要件：

- 長時間の Deep Research が回せる
- 出力先のクラウドストレージにファイルとして書き込めるコネクタ／MCP がある

参考実装：**claude.ai + Google Drive コネクタ**。

### 2. クラウドストレージ（共有レイヤ）

要件：

- クラウド LLM 側から markdown を新規作成できる
- ローカルクライアントで同期できる、または rclone 等で定期 pull できる
- フォルダ ID／パスが安定して取得できる

参考実装：**Google Drive**。フォルダ構成例：

```
ConferenceVault/
├── 00-inbox/              ← クラウド LLM が投入（status: raw）
├── 01-research/           ← Claude Code が整理（status: reviewed）
│   ├── people/            ← 登壇候補・有識者
│   ├── companies/         ← スポンサー候補・パートナー
│   ├── themes/            ← 業界トレンド・コアテーマ素材
│   └── venues/            ← 会場・運営知見
├── 02-references/         ← 外部資料の参照リンク集
├── 03-projects/
│   └── {event-name}/      ← イベント別の作業空間（Memory.md 含む）
├── templates/
└── Memory.md              ← 領域全体の状態
```

フォルダ ID を控えておくと、クラウド LLM 側のプロンプトに「このフォルダ ID 配下に書け」と
直接指示できる。

### 3. ローカル同期

要件：

- クラウドストレージの内容がローカルファイルシステムにミラーされる
- 競合解決ルールが明確（最終更新が勝つ／コンフリクトファイルが残る等）

参考実装：**Google Drive デスクトップクライアント**。

### 4. 読み込み MCP（Claude Code 側）

要件：

- ローカルパスを base にして list／read／search ができる
- 検索は markdown 本文＋フロントマターの両方を見られる

参考実装：**Obsidian MCP**（Vault のローカルパスを指定）。
代替：filesystem MCP、ripgrep ベースの自前 MCP 等。

`.mcp.json` の最小例（パスとサーバ名は環境に合わせて調整）：

```json
{
  "mcpServers": {
    "vault": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "<Vault のローカルパス>"]
    }
  }
}
```

## 運用ルール

### 書き込み権限の分離

| ディレクトリ | 書き込み主体 | 状態 |
|---|---|---|
| `00-inbox/` | クラウド LLM のみ | `status: raw` |
| `01-research/` | Claude Code のみ | `status: reviewed` |
| `03-projects/{event}/` | Claude Code 主、クラウド LLM 補 | 任意 |
| `Memory.md`（領域・イベント） | Claude Code 主、人間補 | 任意 |

同期コンフリクトを避けるため、**同じファイルを両側から同時に書かない**。

### フロントマター規約

すべての markdown は以下の最小フロントマターを持つ：

```yaml
---
status: raw | reviewed
type: person | company | theme | venue
sources: [URL1, URL2]
created: 2026-05-19
updated: 2026-05-19
---
```

`type` は 3D フレームワーク（[ADR-0002](../decisions/0002-3d-research-framework.md)）の軸に対応。

### ファイル命名

`YYYY-MM-DD_<テーマ>.md`（例：`2026-05-19_大規模分散システムの可観測性.md`）。
日付は最初の整理日。後で更新しても変えない。

### inbox 整理フロー（Claude Code 側）

1. `00-inbox/` を `list_directory` で確認
2. ファイルを `read_file` で読む
3. ハードゲート評価（[ADR-0003](../decisions/0003-matrix-b-research-hardgate.md)）に通れば、
   フロントマターの `status` を `raw` → `reviewed` に更新
4. `01-research/{type}/` 配下へ移動
5. 関連ノートに `[[wikilink]]` 形式でリンク
6. 通らなければ却下理由をフロントマターに追記して保留

採用率は ADR-0003 のとおり 15-25% が目安。

### Memory.md の更新タイミング

- セッション開始：`Memory.md`（領域＋イベント）を読み、現在のフェーズを把握
- 作業区切り：確定事項・調査済みトピック・次にやることを書き戻す
- セッション終了：`updated` 日付を更新、セッション履歴に 1 行追記

## 典型的な失敗パターン

| 症状 | 原因 | 対策 |
|---|---|---|
| `00-inbox/` がただのゴミ箱になる | inbox 整理を後回しにし続けた | Phase 3 の完了条件に「inbox 0 件」を入れる |
| クラウド LLM が出した URL が `01-research/` から消える | フロントマターの `sources` を残さず本文だけコピーした | フロントマター必須を運用ルールに固定 |
| 同期コンフリクト | 同じファイルを両側から編集した | 書き込み権限の分離ルールを徹底 |
| Claude Code が古い情報を返す | ローカル同期が止まっていた | セッション開始時に同期状態を一度確認 |
| 別イベントの知見が引けない | Vault がイベント単位で完全分離されていた | `01-research/` は領域共通、`03-projects/{event}/` のみイベント別 |

## ベンダー差し替えの目安

| レイヤ | 差し替え候補 | 注意点 |
|---|---|---|
| クラウド LLM | claude.ai／その他 Deep Research 系 LLM | Google Drive 等への直接書き込みコネクタが必要 |
| クラウドストレージ | Google Drive ／ Dropbox ／ OneDrive ／ S3 互換 | API でフォルダ ID／パスが安定取得できること |
| ローカル同期 | 各社デスクトップクライアント／rclone | 同期間隔と競合解決ルールを確認 |
| 読み込み MCP | Obsidian MCP ／ filesystem MCP ／ 自前 | base path をプロジェクトごとに分離 |

## 関連

- ADR：[0005 — リサーチナレッジパイプライン](../decisions/0005-research-knowledge-pipeline.md)
- フロー：[`flow.md`](flow.md) の Phase 2／Phase 3
- スキル：`skills/phase-2-matrix-a/`、`skills/phase-3-matrix-b/`、
  `skills/validation/hardgate-evaluation/`
