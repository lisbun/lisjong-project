# ADR 0014 — Consolidate AI Development in lisjong

## Status

方針は2026-12-31 UTCに[ユーザーが決定](https://github.com/lisbun/lisjong-project/issues/175)。以下の責務分担は、本ADRを含むPRのmergeをもって採用する。移行の段階・条件・完了確認は[#175](https://github.com/lisbun/lisjong-project/issues/175)を正本とする。

## 決定

1. 今後のAI開発を、公開のままの `lisjong` に集約する。対象は、AIの計算、牌譜の復元、正解作成、学習・予測、今後の対局比較。
2. `lisjong-learning` は進行中のT1（[#155](https://github.com/lisbun/lisjong-project/issues/155)）を完了または中止まで担当する。その後は履歴として残し、新規開発をしない。使う部分は、T1の終了後に `lisjong` へ移す。
3. `lisjong-arena` は、過去の実験と再現、seedの記録、外部対局への接続（稼働中のbotと、今後のbotをつなぐために必要な最小の変更を含む）、進行中のT1と、残す機能の保守を担当する。それ以外の新規開発をしない。接続や対局の実施には、従来どおり個別の承認が要る。
4. `lisjong-engine`、`lisjong-play`、`lisjong-study` の責務は変えない。
5. `lisjong-learning` から移す自作のソースコードと文書は、`lisjong` と同じMITで公開する。牌譜・学習データ・学習済みモデルは含めない。

> 2027-01-01 追記：下の「評価の決まりを一緒に移す」と「seedと記録の形式」のseedの項は、[ADR 0015](0015-lighten-development-rules.md)で置き換えた。`lisjong` のseedは `lisjong` の1ファイルで管理する。

## 移行の途中の扱い

部品の担当は、実際に移した時点で切り替わる。まだ移していない牌譜の復元と対局比較は、Arenaの既存の実装を使う。移した部品は `lisjong` を正本とし、元のコードと並行して改良しない。新しい対局比較が必要になった時に、比較の部品を移す。

### 評価の決まりを一緒に移す

- 比較の部品を移すPRで、Arenaの評価の決まりと実行環境の照合を、同じか、より厳しい内容で `lisjong` に移す。対象は、条件の事前固定、局単位の記録、独立検証、artifactの照合、結果の不変条件（Arenaの `AGENTS.md`、`docs/policy-strength-evaluation.md`、`docs/evaluation-artifact-binding-checklist.md`、[ADR 0007](0007-cross-repo-development-environment-identity.md)）。
- これらがそろうまで、`lisjong` で正式評価をしない。
- AIの変更と、比較の計画・判定規則の変更を、同じPRに混ぜない。

### seedと記録の形式

- `lisjong` が実行する対局比較のseedも、Arenaの既存の記録で予約する。同じ `seed_domain` での重複を防ぐためで、実行者ごとに記録を持つADR 0009の規則への例外とする。`lisjong` の版を予約にどう記録するかは、最初の予約の前に決める。
- `lisjong` の復元が作る記録の形式は、`lisjong` が版を管理する。Arenaの既存の形式と記録は、名前も版も変えない。未知の版は拒否する。

## `lisjong` の中の依存方向

矢印は、利用する側から利用される側へ向けている。学習と予測を分ける。

```text
対局比較 -> 予測 -> 本人から見える情報の型・共通計算
学習 -> 予測と共有する特徴量・モデル、牌譜の復元、正解作成 -> 共通計算
```

- 共通計算（向聴数・待ち・ロン可否・点数）は、復元・学習・比較のコードに依存しない。
- RiichiEnvを使うのは、牌譜の復元と対局比較だけ。RiichiEnvと機械学習ライブラリは追加オプションとし、なくても共通計算が動く状態を保つ。
- 予測が受け取るのは、判断した本人から見える情報だけの型とする。相手の実手牌などの正解は、別の型・別のモジュールに置く。
- 予測のコードは、牌譜の復元、正解作成、学習のコードを、間接的にも読み込まない。
- 自動テストで、読み込みの違反と、相手の実手牌だけを変えても予測の入力と出力が変わらないことを確かめる。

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
| [ADR 0012](0012-independent-ai-development-and-evidence-based-adoption.md)・[#74](https://github.com/lisbun/lisjong-project/issues/74)・[#75](https://github.com/lisbun/lisjong-project/issues/75)・[#84](https://github.com/lisbun/lisjong-project/issues/84) | 新規Learningの担当とPolicy状態の記録先を `lisjong` へ変更。「旧資産の移動を要求しない」は、本ADRで決めた範囲に限り置き換える。担当の記述が食い違う場合は本ADRを優先する。集約は、棋力強化を始めるための前提条件にはしない |
| [ADR 0007](0007-cross-repo-development-environment-identity.md) | 照合の原則は維持。`lisjong` で比較を実行する前に、照合の道具を `lisjong` にも用意する |
| [ADR 0002](0002-external-execution-observation-ownership.md) | 牌譜の復元を `lisjong` へ移す。外部対局への接続と稼働中のbotはArenaのまま |
| [ADR 0008](0008-learning-and-learned-policy-ownership.md) | 対局比較の担当を、比較の部品を移した時点でArenaから `lisjong` へ変更。学習と推論の意味を一か所で管理する原則は維持。復元が作る記録の形式は上記のとおり |
| [ADR 0009](0009-owner-scoped-seed-allocation-provenance.md) | `lisjong` が実行する対局比較に限り、Arenaの記録で予約する例外を設ける。それ以外は維持 |

それ以外は維持する。旧ADRの本文は当時の記録として残す。
