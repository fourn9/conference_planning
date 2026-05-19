# Conference Planning

> **Claude Code を、30 分でカンファレンス企画の伴走者にする。**

ソフトウェア／技術系カンファレンスをゼロから企画するための、再利用可能なフレームワークです。
**Claude Code（または任意の LLM エージェント）が伴走者として動く** ことを前提に設計されています。
リサーチ、ターゲット定義、テーマ構造化、登壇者リサーチを段階的に進められます。

## こんな人のためのもの

- 初めてカンファレンスを企画する人
- 既存カンファレンスの大規模リブランディング担当者
- 100〜10,000 人規模の技術イベントを設計する人

**過去のイベントデータがなくても使えます。**「ゼロから始める」場合の代替スキルも用意しています。

## 中身

| パス | 役割 |
|---|---|
| `CLAUDE.md` | Claude Code が起動時に読む最重要指示書。エージェントとしての伴走方法を定義 |
| `AGENTS.md` | 汎用エージェント向けの前提（Claude 以外のエージェント用） |
| `DESIGN.md` | フレームワークの設計思想（一度読めば OK） |
| `conference-planning.yml` | プロジェクト状態ファイル。フェーズ進捗を管理 |
| `docs/` | 人間向けのコンセプトガイド（概観、用語集、フロー） |
| `skills/` | エージェントが各フェーズで呼び出す実行可能スキル |
| `templates/` | エージェントが埋めるアウトプットのひな型 |
| `decisions/` | Architecture Decision Record（方法論の「なぜ」） |
| `methodology/` | 詳細な方法論（背景理論。エージェントが必要に応じて参照） |
| `failure-patterns.md` | よくある失敗パターンと対策 |
| `llms.txt` / `llms-full.txt` | LLM 標準索引（AI エージェントがリポを発見しやすいよう） |

## 30 分でクイックスタート

### 1. リポジトリを clone（または fork）

```bash
git clone https://github.com/fourn9/conference_planning.git
cd conference_planning
```

### 2. イベント基本情報を記入

`conference-planning.yml` を編集：

```yaml
event:
  name: "あなたのカンファレンス名"
  target_attendees: 1500
  open_date: "2027-10"
  is_first_time: true   # 過去データがない場合は true
```

### 3. このディレクトリで Claude Code を起動

```bash
claude
```

Claude Code は自動的に `CLAUDE.md` を読み込み、フレームワーク全体を理解します。

### 4. Claude に伝える

たとえば：

> 「ソフトウェアアーキテクチャ系のカンファレンスを企画したい。
> 対象は中〜大規模企業のテックリードで、1500 人規模。
> 過去のイベントデータはない。Phase 1 から始めたい。」

すると Claude は：

1. `conference-planning.yml` の状態を確認
2. 次の具体的なアクションを提案（軸定義、Matrix A リサーチ など）
3. 該当する `skills/` を呼び出す
4. `templates/` フォーマットで成果物を生成
5. フェーズ完了に応じて `conference-planning.yml` を更新
6. `decisions-log.md` に判断記録を追記（自動作成）

## フェーズ全体

| フェーズ | 成果物 | 時間目安 |
|---|---|---|
| Phase 1: 軸定義 | 規模セグメント × 目的軸（P1-P6）× 職種軸 | 約 30 分 |
| Phase 2: Matrix A | 「規模 × 目的」マップ（IR・戦略ソース） | 半日 |
| Phase 3: Matrix B | 「職種 × 目的」マップ（エンジニアリングソース） | 3〜5 時間 |
| Phase 4: コアテーマ抽出 | クロスカットテーマ、ヒートマップ、聴衆形クラスタ | 2〜4 時間 |
| Phase 4.5: 内部検証 | ターゲット適合エンジニア 2〜4 名への DM ヒアリング | 2〜3 日 |
| Phase 4.6: セッションテーマ構造化 | 大／中／小テーマ階層 + キャッチコピー | 2〜3 日 |
| Phase 5: 登壇者リサーチ | ハードゲート評価済みの候補リスト | 数日〜数週 |

詳細フロー：[`docs/flow.md`](docs/flow.md)

## 過去データがない場合も対応

初めてのイベント（または過去データを使わない選択）の場合、以下の代替入力を用意：

- **Matrix B ジャンル集計** — 自分の Matrix B からジャンル分布を抽出
- **隣接カンファレンス分析** — 同領域の他カンファレンス（QCon、GOTO 等）のセッション分布を分析
- **ターゲット聴衆へのプレヒアリング** — 想定参加者 5〜10 名へ直接調査
- **業界トレンドレポート** — ThoughtWorks Tech Radar、Gartner Hype Cycle 等

詳細：[`docs/when-to-use.md`](docs/when-to-use.md) と [`skills/analysis/`](skills/analysis/)

## コントリビュート

実際のカンファレンス企画から抽出した opinionated なフレームワークです。
フィードバック、事例共有、改善提案を歓迎します。

- **改善提案**: Issue の `feedback` テンプレート
- **事例共有**（「X カンファレンスで使った」など）: `case-study` テンプレート
- **バグ／typo**: `bug-or-typo` テンプレート
- **質問**: `question` テンプレート

詳しくは [`CONTRIBUTING.md`](CONTRIBUTING.md) を参照。

## ライセンス

MIT。詳細は [`LICENSE`](LICENSE) を参照。

## 謝辞

本フレームワークは、ある大規模カンファレンス企画プロジェクトから抽出されました。
方法論は任意の規模・任意の技術系カンファレンスに適用可能なよう汎用化されています。
特定のイベント名、スポンサー、個人情報は本公開リポジトリから意図的に除外されています。
