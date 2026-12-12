# Heuristic正式評価のengine移行方針

方針・残作業の正本: [project #83](https://github.com/lisbun/lisjong-project/issues/83)。本書は移行の境界を定める。Arenaのprotocol承認・実装・校正の完了を意味しない。

Arena側の仕様は[Arena PR #471](https://github.com/lisbun/lisjong-arena/pull/471)で[仕様文書](https://github.com/lisbun/lisjong-arena/blob/main/docs/heuristic-candidate-engine-aabb-half.md)として固定された（2026-10-09、文書のみ）。protocol ID、block構成、主指標、RuleSet値、fixture表、record仕様の正本はその文書である。fixture・record・protocol実装と限定校正の現在地は#83を参照する。これらの完了だけで、候補固有の標本数・環境・実行計画まで確定したとは扱わず、正式評価の開始は別判断とする。

## 範囲と切替条件

[#83](https://github.com/lisbun/lisjong-project/issues/83)は具体的な正式event待ち（DEFERRED）。棋力に基づくStable変更などの判断にはengine版を基本とする。開発比較やMVP、挙動不変の保守に一律の正式評価を課さない。既存証拠の適用範囲を確認し、不足分のみ補う。

切替前にArenaで以下を満たす。満たさない場合は正式評価を開始せず、旧protocolへの無言のfallbackはしない。

1. engine revision・全RuleSet値・game mode・終了条件を明示し、RiichiEnv `4p-red-half`との差分を表にする。既定値への依存だけで一致を主張しない。
2. `arena-heuristic-candidate-engine-aabb-half-v1`（同一lisjong revision・登録Heuristic・学習artifactなし）に適合すること。1 seed 6配置、final_points（内部1 = 0.1 pt）。旧4配置・他protocolのSDや費用を混ぜない。
3. Stableと候補の鳴き・槓・リーチ・和了・終局をPolicy bridgeで検証し、固定fixtureの判断・精算と、採用するversionのbackend gateを確認する。未対応や説明不能な差があれば止める。
4. 対象構成で時間・RSS・費用を校正し、時計・資源監視・停止経路を確認する。#517の約401秒の時計差は未解明。180秒案を流用しない。開発・校正・正式populationを分離する。
5. 狙う効果、独立なblock差の分散、検出力、標本数、主指標、判定法、費用上限を結果を見る前に固定する。

Kの算術下限だけで正規近似を認めない。K・精度、P3・親子の実環境とnative provenance、局記録、独立verify、実行承認と正規seed予約をeventごとに確認する。既存v1の判定法を維持し、事後の追加seed・非劣性への切替をしない。

## Stableと過去証拠

初期Stableの採用は当時のRiichiEnv上の根拠を維持する。同名mainと採用版の同一性は差分・固定入力等で検証し、説明できなければ比較対象を再定義し主張を限定する。

J4の対Stable・対C0両方の実施義務は廃止。J6 / N7は長期比較を行う場合のみ解消する。歴史的C0（2a9debe）は現行bridgeで実行できない。必要なら互換baselineを別identityで決める。両目的の標本・旧Dを混合しない。Overall指定は終了し、旧AABBの固定契約は保存する。

## 局単位記録と統計

engineの `CompletedRound` 精算を正本に、和了・放銃・ツモられ・流局収支・立直/副露・順位分布を最初から記録する。既存arena #432 / #439の重み付けと指標定義を参照し、欠損をゼロとみなさない。

副指標は診断用で、主判定の救済に使わない。局を独立標本として水増しせず、同一seedの席交代を含むblockをprotocolどおり扱う。結果を見ての標本追加、閾値変更、候補変更を行わない。

固定400半荘・旧protocolのSD・所要時間をそのまま移植しない。非劣性を採る場合は許容幅と判定法を事前固定し、単に有意差がないことを非劣性と呼ばない。承認済み月額総予算と当月既支出を確認して計画する。

## ソース確認による差分と検証の入口

仕様固定のownerは[Arena #452](https://github.com/lisbun/lisjong-arena/issues/452)（closed / completed）。fixture検証の記録は[Arena #472](https://github.com/lisbun/lisjong-arena/issues/472)。下表はソース確認であり、対局・fixture実行による適合認証ではない。

確認対象:

- [RiichiEnv v0.4.10 state](https://github.com/smly/RiichiEnv/blob/479c1faeb33d082965eef8198f63261a79c0fce3/riichienv-core/src/state/mod.rs)の `_advance_round` / `_process_end_game`。
- [engine rules](https://github.com/lisbun/lisjong-engine/blob/96b9796c76ef5db8f3968f689a1ca6f3dfc9aa3b/src/lisjong_engine/rules.py)、同revisionの `match_state.py` / `final_score.py`。
- [Arena旧protocol](https://github.com/lisbun/lisjong-arena/blob/db6e38690c0afb5879e666c561718ca0be28cfe9/src/lisjong_arena/heuristic_candidate_aabb/protocol.py)、同revisionの `pyproject.toml` / `lisjong_engine/hanchan.py`。

上のソース確認時点のArena通常pinはengine `8735e89e1aea000ab59368d0368d476787827741`、既存#385は `96b9796c76ef5db8f3968f689a1ca6f3dfc9aa3b`。その後Arena #457 / PR #458で通常pinは `91af75e3aa11520c3b0543719dc74bb4c517ee06` へ更新された。この3版でrules / final_score / match_state / settlementは同じだが、driverと観測hookは異なる（Arena PR #471でのソース差分確認。対局結果の一致確認ではない）。新protocolは `91af75e…` を予定値として明示的に固定し、installed revisionと照合する。通常pinの暗黙継承や#385の存在だけで対応済みとしない。

| 項目 | 旧RiichiEnv/Arena v1 | engine project-standard-v1 | 移行時の扱い |
| --- | --- | --- | --- |
| 持点・返し・順位点 | 25000開始、30000返し、uma 30/10/-10/-30、oka先頭20 | 同じ設定 | 全RuleSet値を保存し、名前だけで一致としない |
| 主指標 | 素点差/1000 + uma + oka | 最終得点に端数処理と飛び賞罰を含む | 旧式を重ねて適用しない。別endpointとして明記 |
| 端数・単位 | 素点100点刻みを0.1ptとして保持 | 既定は非首位の基礎点を0方向へ整数pt化し残差を首位へ。final_points内部1=0.1pt | 内部整数と表示ptの10倍差を検証。内訳を保存 |
| 飛び | 負点で終了。旧主指標に飛び賞罰なし | 0未満で終了、飛び賞10pt/罰-10ptの設定 | 複数受取人・複数飛びの配分もfixture化 |
| 南4以降の親終了 | 連荘・首位・30000以上で終了。途中流局は除外 | 親和了/聴牌終了有効、首位・30000以上 | 同点首位、途中流局を境界fixtureにする |
| 西4の上限 | 親流れなら終了。親連荘は上記終了条件次第で継続し得る | 西4終了で打ち切り | 明確な差。親連荘/途中流局時も確認 |
| 終了時の残供託 | 首位に加算、同点は若いseat優先 | final_riichi_stick_awardsから最終素点へ加算 | 局精算と最終供託を二重計上しない |
| 同点順位 | 終局時首位選定は若いseat優先 | final_rank_tie=SEAT_ORDER | 旧LocalGameResult全順位の経路もfixtureで確認 |
| 役・槓・複数ロン | 上流GameRuleと生成経路に依存 | 複数ロン、三家和流局、槓ドラ遅延、リーチ後槓は待ち/構成保持などを明示 | 全項目の一致は未確認。GameRuleのPython constructorとdefault_tenhouでも三家和の既定が違うため、実際の生成経路を追う |

### 検証contract（現在の残件一覧ではない）

1. **bridge**: Stable系列を使い、chi/pon/daiminkan/ankan/kakan、赤牌、reach/ron/tsumo/pass、複数応答、リーチ後槓を固定局面で検査する。MinimalPolicyの半荘integrationだけで完了としない。
2. **backend**: Rust-only採用後は仕様fixture・回帰・native provenanceと新version gateを使う。過去のPython/Rust照合は旧revisionの証拠として保持する。同じengineと初期条件の再実行で選択・局数・精算・終局理由を確認し、異なるengine間の同seed同牌山は仮定しない。
3. **記録**: 同一実行のCompletedRoundを正本とする。既存hanchan wrapperが返す`CompletedMatch.history`には同一実行の全局の`CompletedRound`が含まれる。局精算・本場/供託・収支はこの履歴を起点とし、既存`focal_outcome_source/engine_source.py`の射影・整合検査の再利用範囲を固定する。履歴だけでは得られない立直/副露等のイベント情報が必要な指標についてのみ、必要なfactとdriver callbackの利用範囲を別に定義する。callback追加を局精算取得の前提にしない。局ID一意性・本場/供託・収支・最終精算の整合と欠損拒否、保存物だけからの再集計を検査する。
4. **protocol**: #385はfocal paired 8半荘/seedの先例であり、AABBのblock設計を承認する根拠ではない。ID、rotation、participant/artifact hash、主指標、CI、採否を#452で固定する。Arena PR #471での固定内容: ID `arena-heuristic-candidate-engine-aabb-half-v1`、1 block = 1 seed × 6配置（4席から候補の2席を選ぶ全通り、6半荘。旧v1の4 rotationsではない）、主指標は `RuleSet.default()` でのengine `final_points`、判定は旧v1と同じ型の両側95%正規近似区間（非劣性判定なし）、正式実行はRust backend。Python照合は旧採用gateの履歴であり、Rust-only採用後の恒常要件ではない。block数はprotocol定数にせず、校正後・結果を見る前にeventごとのlockへ固定する。
5. **校正**: 実装確認後、候補に対応する時間/RSS・当月残予算・独立block分散から標本数を決める工程を別に置く。今回のソース確認だけではseed予約・正式実行へ進めない。

## 計算backend移行との境界

[lisjong #328](https://github.com/lisbun/lisjong/issues/328)と[Arena #531](https://github.com/lisbun/lisjong-arena/issues/531)でRust-only採用を完了した。新gateは `arena-heuristic-candidate-engine-aabb-rust-only-gate-v1`。旧protocol・digest・P2証拠を変更せず、Python全対局比較を恒常要件から外す。

[採用証拠](https://github.com/lisbun/lisjong-arena/issues/531#issuecomment-6381929250)はArena `2c2107c8f1eaf724fc328cb1b1fb842cdf4da5cb`、lisjong `89dd00d54d3651c1a8a720b2bea3933bb2ca0bd5`、記録されたwheel、WSL環境に限る。pin/wheel変更時は新しいidentityでgateを確認し、event lockと一致させる。AWS image上のPASS、旧artifact全件の現物確認、棋力改善を示すものではない。P3・候補固有の未確認行動・seed・protocol・記録整合・標本数/費用の条件は残る。
