# スキル

カンファレンス企画の各フェーズで LLM エージェントが呼び出す実行可能スキル。

## スキルの呼び出し方

Claude Code（または他のエージェント）は起動時に `CLAUDE.md` を読み、
このディレクトリを参照する。ユーザーが Phase X にいる場合、エージェントは
`skills/phase-X-*/skill.md` を読んで番号付き手順に従う。

各スキルの `skill.md` は標準形を持つ：

```markdown
---
name: <スキル名>
phase: <フェーズ番号>
prerequisites: [<前提スキル>]
estimated_time: <時間目安>
---

## Purpose
このスキルが何を作るか。

## When to call this skill
呼び出しのトリガー条件。

## Steps
エージェント向けの番号付き手順。

## Templates used
templates/ への参照。

## Validation
チェックすべきハードゲートと失敗パターン。

## Related
ADR、方法論、失敗パターンへの参照。
```

## スキルインデックス

### フェーズスキル（順次実行）

| スキル | パス | フェーズ |
|---|---|---|
| 軸定義 | `phase-1-axis-definition/` | 1 |
| Matrix A 作成 | `phase-2-matrix-a/` | 2 |
| Matrix B 作成 | `phase-3-matrix-b/` | 3 |
| コアテーマ抽出 | `phase-4-core-themes/` | 4 |
| 内部検証 | `phase-4-5-internal-validation/` | 4.5 |
| セッションテーマ構造化 | `phase-4-6-session-theme-structuring/` | 4.6 |

### 分析スキル（必要に応じて呼び出し）

| スキル | パス | 目的 |
|---|---|---|
| Matrix B ジャンル集計 | `analysis/matrix-b-genre-aggregation/` | 過去データがない場合の過去セッション分布の代替 |
| 隣接カンファレンス分析 | `analysis/adjacent-conference-analysis/` | 関連カンファレンスから外部分布代理 |

### 検証スキル（任意のフェーズから呼び出し）

| スキル | パス | 目的 |
|---|---|---|
| ハードゲート評価 | `validation/hardgate-evaluation/` | リサーチ候補に G1-G7 を適用 |

## 独自スキルを追加する

フレームワークを拡張するには：

1. `skills/<category>/<skill-name>/skill.md` を作成
2. 上記の標準形に従う
3. 自動発見させたい場合は `CLAUDE.md` から参照
4. スキルを共有する PR を開く

`CONTRIBUTING.md` を参照。
