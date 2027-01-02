# lisjong-project

Project-wide architecture, repository boundaries, and roadmap for the lisjong ecosystem.

## 中心となる取り組み

[lisjong-studyの開発・外部公開ロードマップ](docs/study-roadmap.md)を中心に、麻雀の局面を解析し、牌譜上で根拠を確かめ、自分の判断を改善できる環境を育てます。対局AIの強さと人の学習への効果は別々に評価します（[決定と範囲 ADR 0013](docs/decisions/0013-study-centered-goal-and-ownership.md)）。

## 作業を再開する入口

[現在地](STATE.md)から対象のIssue / PRへ進み、必要に応じて[依存条件](BLOCKING.md)と[人の作業](HUMAN.md)を確認します。作業規則は[開発の共通ルール](docs/development-rules.md)です。

## 目的

`lisjong-project` は、lisjong ecosystem 全体の設計・repository責務・依存方向・長期ロードマップを管理する documentation / project coordination repository です。

対局AIの研究では、RiichiLabのDaily Ratingを主指標として測ります。次の数値目標は、現行版の基準値を確認してから決めます（[#151](https://github.com/lisbun/lisjong-project/issues/151)）。[全体戦略](https://github.com/lisbun/lisjong-project/issues/84)・[Learning](https://github.com/lisbun/lisjong-project/issues/74)・[現行判断 ADR 0012](docs/decisions/0012-independent-ai-development-and-evidence-based-adoption.md)を参照してください。

## 正本の分担

```text
lisjong-project
    project-wide architecture
    repository責務
    repository間依存方向
    long-term roadmap
    cross-repository adoption boundary

各実装repositoryのdocs/architecture.md
    そのrepository内部のarchitecture
    concrete contract / implementation boundary

GitHub Issues / PRs
    現在の作業内容
    acceptance criteria
    experiment / implementation result
    進捗・完了状態
```

GitHub上で確認できる現在進捗を本repositoryの恒久文書へ重複して記録しません。STATEは現在作業への短い索引に限定し、完了履歴を蓄積しません。

## Repository

| Repository | 主な責務 |
| --- | --- |
| `lisjong-project` | 横断設計と採用方針・重要判断。runtime依存には含めない |
| [`lisjong`](https://github.com/lisbun/lisjong) | 今後のAI開発の集約先。共通計算、局面解析、牌譜の復元、学習・予測、今後の対局比較、既存契約とHeuristic・既存Learning資産の維持 |
| `lisjong-learning` | T1（2027-01-01に完了）までの学習AIの履歴。新規開発をしない |
| [`lisjong-engine`](https://github.com/lisbun/lisjong-engine) | 日本式リーチ麻雀のルール、状態遷移、合法手、game / match進行、first-party deterministic execution substrate |
| [`lisjong-arena`](https://github.com/lisbun/lisjong-arena) | 過去の実験と再現、seedの記録、外部対局への接続と、残す機能の保守。それ以外の新規開発はしない |
| [`lisjong-play`](https://github.com/lisbun/lisjong-play) | 牌譜再生、卓と解析情報の可視化。人間対局・観戦の維持 |
| `lisjong-study` | 個人向けの半荘分析、教材自動生成、復習、能力診断、公開版の提供 |

## 開発場所の集約

今後のAI開発は `lisjong` に集約します（[ADR 0014](docs/decisions/0014-consolidate-ai-development-in-lisjong.md)、移行計画[#175](https://github.com/lisbun/lisjong-project/issues/175)）。部品の担当は実際に移した時点で切り替わり、それまではArenaの既存の実装を使います。過去の実験とseedの記録はArenaに残します。

`lisjong-play` はgame rulesやstate transitionを再実装せず、`lisjong-engine` のplayer-safe public boundaryをconsumerとして利用します。AI seatを含む場合も、既存ownerのPolicy / execution boundaryをreuseします。

## External research source boundary

外部AI、外部model、外部牌譜・log、program output等をresearch sourceとして利用する場合は、技術的に取得・実行できることと、学習利用できることを分離します。

```text
identity / provenance
    ↓
private execution / acquisition basis
    ↓
retention basis
    ↓
ML / distillation use basis
    ↓
redistribution basis
```

これらは独立した判断です。

```text
technically accessible
!= approved training data

program may be executed
!= generated labels may be used for ML

output may be retained
!= generated corpus may be redistributed
```

外部sourceをtraining dataへ昇格する前に、exact source / revision / model or weight provenanceと該当する利用条件を記録し、曖昧な用途は楽観的に `GO` と解釈しません。player-visible serving inputとprivileged / oracle情報の境界も別途維持します。

詳細な責務境界と依存方向は [Architecture](docs/architecture.md) を参照してください。
長期的な能力ロードマップは [Roadmap](docs/roadmap.md) を参照してください。
麻雀の判断能力とその測定については [Mahjong AI Capability Taxonomy v0.1（任意の設計参考）](docs/mahjong-ai-capabilities/README.md) を参照してください。
RiichiLabのexternal live strength recordは [RiichiLab external strength registry](docs/riichilab-strength-registry.md) を参照してください。
麻雀評価のsample size・uncertainty・cluster bootstrap・探索/検証の横断原則は [Mahjong evaluation statistics](docs/mahjong-evaluation-statistics.md) を参照してください。
外部麻雀AIの技術調査: [Miai — 学習・評価・公開資産・ライセンス](docs/research/miai.md)、[公開麻雀AIの横断調査（2027-01）](docs/research/public-mahjong-ai-survey-2027-01.md)、[検討・練習ツールの調査（2027-01）](docs/research/mahjong-review-tools-2027-01.md)（参考資料、採用判断ではない）。

外部記事の記録（参考資料）: はじけない源内 — [平時打牌の差し替え比較](docs/research/hajikenine-early-discard.md)（無料公開部分のみ確認）、[RiichiLab上位AI 38体の副露率](docs/research/hajikenine-call-rate-landscape.md)、[合議・鳴き調整・推論速度の開発記録](docs/research/hajikenine-bot-development.md)。
seed allocation / freshness / cross-owner provenanceの横断contractは [Seed allocation / provenance contract](docs/seed-allocation-provenance.md) を参照してください。

## Issue placement

主たる意味契約のownerで扱います。今後のAI開発は `lisjong`、過去の実験・seed・外部対局への接続はArenaへ置きます。詳細は[責務と依存方向](docs/architecture.md#issue-placement-rules)を参照してください。

repository境界そのものを変更する提案や、複数repositoryへまたがる設計判断は `lisjong-project` で扱います。個別repository内部の実装・設計・進捗は、それぞれのrepositoryで管理します。

## Architecture Decision Records

長期的な影響があり、後から理由を再確認する価値がある横断的な設計判断だけを `docs/decisions/` にADRとして残します。

- [ADR 0001: Repository boundaries](docs/decisions/0001-repository-boundaries.md)
- [ADR 0002: External execution and observation ownership](docs/decisions/0002-external-execution-observation-ownership.md)
- [ADR 0003: External research source use boundary](docs/decisions/0003-external-research-source-use-boundary.md)
- [ADR 0004: Champion family separation](docs/decisions/0004-champion-family-separation.md)
- [ADR 0005: Overall Champion determination by AABB half-game](docs/decisions/0005-overall-champion-aabb-half.md)
- [ADR 0006: RiichiLab external strength registry](docs/decisions/0006-riichilab-external-strength-registry.md)
- [ADR 0007: Cross-repository development environment identity](docs/decisions/0007-cross-repo-development-environment-identity.md)
- [ADR 0008: Learning and Learned Policy ownership](docs/decisions/0008-learning-and-learned-policy-ownership.md)
- [ADR 0009: Owner-scoped seed allocation and provenance](docs/decisions/0009-owner-scoped-seed-allocation-provenance.md)

- [ADR 0010: Rust production core and Python research](docs/decisions/0010-rust-production-python-research.md)
- [ADR 0011: Autonomous strength loop decisions](docs/decisions/0011-autonomous-strength-loop.md)（凍結、[旧準備資料](docs/autonomous-loop-readiness.md)）
- [ADR 0012: Independent AI Development and Evidence-Based Adoption](docs/decisions/0012-independent-ai-development-and-evidence-based-adoption.md)（現行。旧ADRの適用範囲を含む）
- [ADR 0013: Study-Centered Goal and Repository Ownership](docs/decisions/0013-study-centered-goal-and-ownership.md)（現行。中心目標とStudy・Playの責務）
- [ADR 0014: Consolidate AI Development in lisjong](docs/decisions/0014-consolidate-ai-development-in-lisjong.md)（現行。今後のAI開発の集約先）
- [ADR 0015: Lighten Development Rules](docs/decisions/0015-lighten-development-rules.md)（現行。開発の手続きを軽くする）

Heuristic正式評価の切替条件は [engine移行方針](docs/engine-evaluation-transition.md) を参照してください。
Issueの旧本文の保存文書: [全体戦略 #84](docs/history/issue-84-until-2026-12-22.md)、[Learningの方針 #74](docs/history/issue-74-until-2026-12-22.md)（履歴。現行の方針は各Issueの本文）。

ADRはhistorical decision recordです。現在のtarget architectureは [Architecture](docs/architecture.md) を正本とします。

## License

このrepositoryの文書は [MIT License](LICENSE) の下で公開します。
