# はじめに

リポジトリを clone してから Phase 1 完了までの 30 分ガイド。

## 前提

- Claude Code がインストール済み（または `CLAUDE.md` を読みスキルに従う任意の LLM エージェント）
- イベントの大まかなイメージ（ターゲット聴衆、規模感、領域）
- 30 分

## ステップ 1：clone して探索（5 分）

```bash
git clone https://github.com/fourn9/conference_planning.git
cd conference_planning
ls
```

以下が見えるはず：

```
CLAUDE.md  AGENTS.md  DESIGN.md  README.md  LICENSE  CONTRIBUTING.md
conference-planning.yml
docs/  skills/  templates/  decisions/  methodology/  .github/
llms.txt  llms-full.txt  failure-patterns.md
```

## ステップ 2：`conference-planning.yml` を記入（5 分）

`conference-planning.yml` を開いて、プレースホルダを置き換える：

```yaml
event:
  name: "MyTech Conference 2027"      # あなたのイベント名
  target_attendees: 1500              # 大まかな参加者数
  open_date: "2027-10"                # YYYY-MM
  is_first_time: true                 # 過去開催なしなら true
```

`phases:` セクションはそのまま（すべて pending）。Claude が更新する。

`adaptation:` はフェーズスキップが分かっている場合のみ変更：

```yaml
adaptation:
  use_matrix_a: true
  use_matrix_b: true
  use_internal_validation: true
  use_historical_data: false   # 過去データがない場合は重要！
```

## ステップ 3：Claude Code を起動（1 分）

```bash
claude
```

Claude は自動的に `CLAUDE.md` を読み、伴走者になる。

## ステップ 4：Claude にイベントを伝える（3 分）

最初のメッセージ例：

> 「SaaS エンジニアリングカンファレンスを企画したい。ターゲットは
> 中規模企業（50〜500 人エンジニア）のバックエンド・フルスタックエンジニアと
> テックリード。約 1500 人。初回開催。Phase 1 から始めたい。」

Claude は：

1. `conference-planning.yml` を読む
2. ゴールを確認し、必要ならデフォルトを領域に適応
3. Phase 1：軸定義を提案

## ステップ 5：Claude と Phase 1 を進める（15 分）

Claude は `skills/phase-1-axis-definition/skill.md` を開いてガイドする：

- **規模軸**：5 つのデフォルトセグメントを確認または調整
- **目的軸**：6 つのデフォルト目的（P1-P6）を確認または調整
- **職種軸**：7 つのデフォルト職種を確認または調整

アウトプットは短い markdown ファイル。自分の作業ディレクトリに保存
（このリポには **保存しない** — イベントデータはあなたのもの）。

アウトプット例：

```markdown
# MyTech Conference 2027 — 軸定義

## 規模セグメント（5）
- エンタープライズ SaaS（1000+ 従業員）
- 成長期 SaaS（200-1000）
- Series B-C（50-200）
- Seed-Series A（10-50）
- PMF 前（<10）

## 目的軸（P1-P6、適応版）
- P1：新規プロダクト立ち上げ
- P2：既存プロダクトのスケール
- P3：マルチプロダクト統合
- P4：レガシーモダナイゼーション
- P5：AI 機能追加
- P6：AI ネイティブ再構築

## 職種軸（7）
- BE / フルスタックエンジニア
- テックリード
- EM
- SRE
- インフラ
- セキュリティ
- データ
```

## ステップ 6：Claude が状態を更新（1 分）

Claude が `conference-planning.yml` を更新：

```yaml
phases:
  phase_1_axis_definition:
    status: completed
    notes: "5 規模セグメント、6 目的、7 職種を確定。カスタマイズ：..."
```

そして `decisions-log.md`（自動作成）に追記：

```markdown
## 2027-04-01
- Phase 1 完了。規模軸を SaaS コンテキスト用に適応（5 セグメント）。
  目的軸はデフォルト維持。職種軸はデフォルト維持。
```

## Phase 2 へ進める準備が整いました

Claude は提案する：「Phase 1 完了。Phase 2（Matrix A）へ進めますか？」

Phase 2 は約半日（主に claude.ai のような Deep Research モデルに委譲）。
Claude がリサーチプロンプトを生成する。

## よくある次の質問

### 「Claude の提案に同意できない場合？」
反論してください。Claude は opinionated ですが独断的ではない。
該当する ADR（`decisions/`）を参照すると、検討された代替案が見える。

### 「詰まって、何が正しいか分からない場合？」
Claude に聞く：「ここでのトレードオフは？」 Claude は decisions/ ADR と
文書化された代替案を提示する。

### 「自分の作業のアウトプットはどこに置く？」
このリポの外。リポはスキルとテンプレートを提供する。あなたのイベントデータ
（マトリクス、テーマリスト、登壇者ショートリスト）はあなた自身の作業ディレクトリや
プライベートリポに属する。

### 「フェーズをスキップできる？」
小さなイベント（<200 参加者）や、ステークスの低い社内カンファレンスならイエス。
[`when-to-use.md`](when-to-use.md) を参照。

### 「非エンジニアリング系カンファレンスでも使える？」
デフォルト軸はエンジニアリング寄りですが、構造（規模 × 目的 × 職種、ハードゲート、
テーマ構造化）は汎化する。Phase 1 で軸を適応してください。

## 次に読むもの

- [`flow.md`](flow.md) — フェーズ別フローの全体像
- [`glossary.md`](glossary.md) — スキルで見る用語
- [`../failure-patterns.md`](../failure-patterns.md) — 避けるべき落とし穴
