# Heuristic正式評価のengine移行方針

移行の境界と、正式評価を始めるときの条件の正本。いつ正式評価が必要かは[全体戦略 #84](https://github.com/lisbun/lisjong-project/issues/84)の4章と[ADR 0012](decisions/0012-independent-ai-development-and-evidence-based-adoption.md)に従う。検討の経緯は[project #83](https://github.com/lisbun/lisjong-project/issues/83)に残す。本書は、正式評価の実行やArenaのprotocol変更を承認しない。

Arena側の仕様は[Arena PR #471](https://github.com/lisbun/lisjong-arena/pull/471)で[仕様文書](https://github.com/lisbun/lisjong-arena/blob/main/docs/heuristic-candidate-engine-aabb-half.md)として固定された（2026-10-09、文書のみ）。protocol ID、block構成、主指標、RuleSet値、fixture表、record仕様の正本はその文書である。fixture・record・protocol実装と限定校正の記録は「準備と校正の記録」にまとめた。これらの完了だけで、候補固有の標本数・環境・実行計画まで確定したとは扱わず、正式評価の開始は別判断とする。

## 範囲と切替条件

**現在、予定している正式評価はない。** 候補と目的が決まったら、Arenaにそのeventの実行票Issueを作り、下の条件を解消してから実行の承認を得る。それまで事前の準備や定期的な互換性確認は求めない。棋力に基づくStable変更などの判断にはengine版を基本とする。開発比較やMVP、挙動不変の保守に一律の正式評価を課さない。既存証拠の適用範囲を確認し、不足分のみ補う。

切替前にArenaで以下を満たす。満たさない場合は正式評価を開始せず、旧protocolへの無言のfallbackはしない。

1. engine revision・全RuleSet値・game mode・終了条件を明示し、RiichiEnv `4p-red-half`との差分を表にする。既定値への依存だけで一致を主張しない。
2. `arena-heuristic-candidate-engine-aabb-half-v1`（同一lisjong revision・登録Heuristic・学習artifactなし）に適合すること。1 seed 6配置、final_points（内部1 = 0.1 pt）。旧4配置・他protocolのSDや費用を混ぜない。
3. Stableと候補の鳴き・槓・リーチ・和了・終局をPolicy bridgeで検証し、固定fixtureの判断・精算と、採用するversionのbackend gateを確認する。未対応や説明不能な差があれば止める。
4. 対象構成で時間・RSS・費用を校正し、時計・資源監視・停止経路を確認する。#517の約401秒の時計差は未解明。180秒案を流用しない。開発・校正・正式populationを分離する。
5. 狙う効果、独立なblock差の分散、検出力、標本数、主指標、判定法、費用上限を結果を見る前に固定する。

Kの算術下限だけで正規近似を認めない。K・精度、P3・親子の実環境とnative provenance、局記録、独立verify、実行承認と正規seed予約をeventごとに確認する。既存v1の判定法を維持し、事後の追加seed・非劣性への切替をしない。

## eventごとに解消する条件

記号（J / N / P）は[Arena #472](https://github.com/lisbun/lisjong-arena/issues/472)と既存の記録に合わせた。暫定値を全event共通の定数にしない。

この表だけで開始を判断しない。次の正本の条件も、eventの計画時にすべて満たす。

| 正本 | 従う内容 |
| --- | --- |
| [Arenaの実行文書](https://github.com/lisbun/lisjong-arena/blob/main/docs/engine-aabb-evaluation.md) §7・§8.4 | 残る開始条件とRust-only gate。同文書の「project #83のgate」は、本書のこの章の条件を指す |
| [protocol仕様](https://github.com/lisbun/lisjong-arena/blob/main/docs/heuristic-candidate-engine-aabb-half.md) §10.7・§12 | 取得から集計までの実行前確認と、未確認事項 |
| [局recordの仕様](https://github.com/lisbun/lisjong-arena/blob/main/docs/engine-aabb-kyoku-record.md) §6 | 第2層の公開factを含む、記録側に残る確認 |
| [全体戦略 #84](https://github.com/lisbun/lisjong-project/issues/84)の4章・5章 | 評価の規律、予算、承認の境界 |
| [seed契約](seed-allocation-provenance.md) | 予約、状態遷移、衝突と新規性の確認 |

既に凍結した実験計画は、その計画の契約に従う。

| 条件 | 扱い |
| --- | --- |
| J1 / N9: 標本数と精度 | 重要な効果量、独立block差の分散、検出力、費用、正規近似の妥当性を事前に確認する |
| J2: timeoutと停止 | 採用する環境と候補の校正から決める。他の実験の上限を流用しない |
| J3 / J5: backend | Rust必須版では[Arena #531](https://github.com/lisbun/lisjong-arena/issues/531)のgateを使う。旧revisionの再実行には旧契約を守る |
| J4: 対C0と対Stable | 両方の実施義務は廃止。目的に合う相手を事前に固定する |
| J6 / N7: 歴史的C0 | 対C0比較をするときだけ解消する |
| P3とversion gate | revision、wheel、実行環境、親子process、native provenanceの一致と、候補固有の行動・記録・情報境界を確認する。槓や九種九牌を選ぶ候補は、その適用と槓factの記録を候補ごとに確認する。worker数の変更、並列化、AWSの利用は、適用する構成で確認する |
| 校正と資源 | 既存の校正は、対象と適用範囲が一致する場合だけ再利用する。不足分は承認を得た限定校正で補う |
| 実行計画と承認 | 候補と相手の正確な同一性、protocol、主指標、標本数、採否、停止、資源上限、独立verify、担当、費用を固定し、ユーザーの実行承認と正規のseed予約を得る |

- v1が受け付けるのは、同一lisjong revisionの登録Heuristicで、学習artifactのないものに限る。新しいLearningやHybridには、対応または別protocolの判断が要る。guardは外さない。
- 新しいルール、engine revision、protocolを使う場合は、同一性と再適格化の条件を定める。自動的に互換とはみなさない。
- 校正、開発、正式評価のseedを分ける。使用済みとRETIREDのseedは再利用しない。正式な検定を繰り返すときは、偽陽性の累積を計画時に考慮する。
- 結果は、不通過、INCONCLUSIVE、技術的なSTOP / INVALID、未実行を区別して記録する。
- AWSは月USD 20（既支出込み・credit適用前）を上限とする。課金Launch、予算の変更、ユーザーPCの利用には、それぞれ個別の承認が要る。
- 必要な検出力が予算内で得られない場合は、正式評価を見送り、開発比較や候補の改善を検討する。結果の後で閾値を緩めない。
- 旧RiichiEnv側の未確認項目N10は、新旧の比較を説明するときだけ確認する。

## 準備と校正の記録

完了した準備を一律にやり直さない。証拠と対象eventの差分を確認し、不足だけを補う。

| 記録 | 結果と適用範囲 |
| --- | --- |
| [Arena #472](https://github.com/lisbun/lisjong-arena/issues/472) | N1〜N6とN8は記録の範囲で解消。槓と九種九牌は候補の提示と変換までで、適用は候補ごとに確認する。N7とN9は未解決 |
| [Arena #513](https://github.com/lisbun/lisjong-arena/issues/513) / [#514](https://github.com/lisbun/lisjong-arena/issues/514) | 局record、protocol、lock、6配置の実行、result、verifyを実装済み。正式eventを完走した証拠ではない |
| [Arena #517](https://github.com/lisbun/lisjong-arena/issues/517) | 1向聴守備候補の限定校正（32 block、WSL、1 worker）。SD 19.45（bootstrap上限23.60）、1 ptの差に必要な標本は2,971〜4,371 block、8.8〜12.9日の見積もり |
| [Arena #531](https://github.com/lisbun/lisjong-arena/issues/531) | Rust-only gateを採用。証拠は記録されたrevision、wheel、WSL環境に限る |
| [Arena #591](https://github.com/lisbun/lisjong-arena/issues/591#issuecomment-6898904723) | RRの開発比較、500 block。+0.854 pt、95%区間 [−0.645, +2.352]、INCONCLUSIVE-DEVELOPMENT |
| [Arena #645](https://github.com/lisbun/lisjong-arena/issues/645#issuecomment-7827368487) | RR＋lisjong #402の開発評価、24 block。SD 10.015、1 ptの差に必要な参考規模は約787 block、約86 CPU時間。判定はREVIEW-COSTで、優劣は未判定。#402は不採用で終了し、追加対局はしない。正式評価の推奨値ではない |
| [Arena #625](https://github.com/lisbun/lisjong-arena/issues/625) | 分散削減は中止（NOT-RUN）。正式評価の前提にしない。未解決の監視経路を、別eventの合格とも扱わない |

開発評価のSDと費用は、候補、構成、環境が違えば変わる。別のeventにそのまま使わず、開発の結果を正式評価の根拠にしない。

## Stableと過去証拠

初期Stableの採用は当時のRiichiEnv上の根拠を維持する。同名mainと採用版の同一性は差分・固定入力等で検証し、説明できなければ比較対象を再定義し主張を限定する。

歴史的C0（2a9debe）は現行bridgeで実行できない。必要なら互換baselineを別identityで決める。対Stableと対C0の標本や、旧protocolのDを混ぜない。Overall指定は終了し、旧AABBの固定契約は保存する。

## 局単位記録と統計

engineの `CompletedRound` 精算を正本に、和了・放銃・ツモられ・流局収支・立直/副露・順位分布を最初から記録する。既存arena #432 / #439の重み付けと指標定義を参照し、欠損をゼロとみなさない。

副指標は診断用で、主判定の救済に使わない。局を独立標本として水増しせず、同一seedの席交代を含むblockをprotocolどおり扱う。結果を見ての標本追加、閾値変更、候補変更を行わない。

固定400半荘・旧protocolのSD・所要時間をそのまま移植しない。v1は非劣性を判定しない。非劣性など別の判定法が必要なら、結果を見る前に別契約として個別に判断し、許容幅と判定法を固定する。有意差がないことを非劣性とは呼ばない。承認済み月額総予算と当月既支出を確認して計画する。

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
