# Decisions

フレームワークが特定の方法論判断を下した *なぜ* を説明する Architecture Decision Record（ADR）。

## ADR を参照するタイミング

- フレームワークのデフォルトに同意できず、代替が検討されたか知りたい
- 新しい領域にフレームワークを適応していて、変更が既存の推論と衝突しないか
  知りたい
- Claude ／あなたの LLM エージェントが ADR を参照 — トレードオフを理解するために
  読む

## ADR インデックス

- [0001 — ソース評価と規模 × フェーズクロスカット](0001-research-source-evaluation.md) — 2026-05
- [0002 — 3D リサーチフレームワーク（規模 × 目的 × 職種）](0002-3d-research-framework.md) — 2026-05
- [0003 — Matrix B リサーチの採否ハードゲートとプロセス規律](0003-matrix-b-research-hardgate.md) — 2026-05
- [0004 — セッションテーマ構造化方法論](0004-session-theme-structuring.md) — 2026-05
- [0005 — リサーチナレッジパイプライン（claude.ai ↔ Claude Code）](0005-research-knowledge-pipeline.md) — 2026-05

## 新しい ADR の作成

`template.md` を出発点として使用。PR を開く — ADR か小さな方法論更新かが不明なら
先に Issue で議論する。

## 番号付け

連番。新しい ADR には次の番号が付く。番号は ADR が置き換えられても再利用されない。

## ライフサイクル状態

- **Proposed**：ドラフト、議論中
- **Accepted**：フレームワークに採用（現在のデフォルト動作）
- **Superseded**：後の ADR で置き換え（両方をクロスリファレンス）
- **Deprecated**：もはや推奨しないが参考のため保持
