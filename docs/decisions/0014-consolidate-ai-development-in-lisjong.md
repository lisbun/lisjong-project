# ADR 0014 — Consolidate AI Development in lisjong

## Status

方針は2026-12-31 UTCに[ユーザーが決定](https://github.com/lisbun/lisjong-project/issues/175)。以下の責務分担は、本ADRを含むPRのmergeをもって採用する。移行の段階・条件・完了確認は[#175](https://github.com/lisbun/lisjong-project/issues/175)を正本とする。

## 決定

1. 今後のAI開発を、公開のままの `lisjong` に集約する。対象は、AIの計算、牌譜の復元、正解作成、学習・予測、今後の対局比較。
2. `lisjong-learning` は進行中のT1（[#155](https://github.com/lisbun/lisjong-project/issues/155)）を完了または中止まで担当する。その後は履歴として残し、新規開発をしない。使う部分は、T1の終了後に `lisjong` へ移す。
3. `lisjong-arena` は、過去の実験と再現、seedの記録、稼働中のbot、進行中のT1を担当する。それ以外の新規開発をしない。
4. `lisjong-engine`、`lisjong-play`、`lisjong-study` の責務は変えない。
5. `lisjong-learning` から移す自作のソースコードと文書は、`lisjong` と同じMITで公開する。牌譜・学習データ・学習済みモデルは含めない。

## 移行の途中の扱い

部品の担当は、実際に移した時点で切り替わる。まだ移していない牌譜の復元と対局比較は、Arenaの既存の実装を使う。移した部品は `lisjong` を正本とし、元のコードと並行して改良しない。新しい対局比較が必要になった時に、比較の部品を移す。

## `lisjong` の中の依存方向

矢印は、利用する側から利用される側へ向けている。

```text
対局比較 -> 学習・予測 -> 牌譜の復元・正解作成（学習時のみ） -> 共通計算
```

- 共通計算（向聴数・待ち・ロン可否・点数）は、復元・学習・比較のコードに依存しない。
- RiichiEnvを使うのは、牌譜の復元と対局比較だけ。RiichiEnvと機械学習ライブラリは追加オプションとし、なくても共通計算が動く状態を保つ。
- 予測のコードは、相手の実手牌を扱う正解作成のコードを読み込まない。
- 違反は自動テストで検出する。

## 理由

- 2026-12-31時点で、Arenaの変更363件のうち55件が `lisjong` かengineの版指定を変えていた（他の変更と一緒のものを含む）。両方にまたがる変更は、両方の自動テストを待つ。
- 調べた公開AI（Mortal、Epsilon、Hydra、kanachan、PxR）は、いずれもAI本体と学習を同じリポジトリに置いている。公開ページと設定ファイルの静的調査であり、非公開の運用は分からない。

## 将来の非公開化

コア部分の以後の開発を、新しい非公開リポジトリへ移す選択肢を残す。公開済みの版は取り戻せない。次のどれかの直前に、ユーザーが判断する。

- 比較で明らかな改善が出た学習方法や設定を、公開リポジトリに入れる前
- 学習済みモデルを外部に出す前
- 対外的な棋力目標（[#84](https://github.com/lisbun/lisjong-project/issues/84)・[#151](https://github.com/lisbun/lisjong-project/issues/151)）に近づいた時

## 変えないこと

- 進行中のT1の実行条件、版、承認範囲。
- 過去の実験結果、seed、artifact、Stable・Development・稼働版の扱い。
- 新規Learningの言語方針（Rust-first / Python-allowed）。
- 棋力・推定精度・解析の有用性を分けて評価する原則、情報境界、個別承認が必要な操作。
- 本ADRは、牌譜取得、学習、対局、課金、リポジトリの公開範囲やGitHub設定の変更を承認しない。

## 旧判断との関係

| 旧判断 | 本ADRで変わる部分 |
| --- | --- |
| [ADR 0012](0012-independent-ai-development-and-evidence-based-adoption.md)・[#75](https://github.com/lisbun/lisjong-project/issues/75) | 新規Learningの担当を `lisjong` へ変更。「旧資産の移動を要求しない」は、本ADRで決めた範囲に限り置き換える |
| [ADR 0002](0002-external-execution-observation-ownership.md) | 牌譜の復元を `lisjong` へ移す。外部対局への接続と稼働中のbotはArenaのまま |
| [ADR 0008](0008-learning-and-learned-policy-ownership.md) | 対局比較の担当を、比較の部品を移した時点でArenaから `lisjong` へ変更。学習と推論の意味を一か所で管理する原則は維持 |
| [ADR 0009](0009-owner-scoped-seed-allocation-provenance.md) | 変更なし。Arenaのseed記録を正本として使い続ける |

それ以外は維持する。旧ADRの本文は当時の記録として残す。
