# Roadmap

## 中心目標

[打牌研究室（仮称）](study-roadmap.md)を個人利用から一般公開へ育てます。最初の横断課題は、合成牌譜の同じ判断を再生・解析し、生成AIなしで一問を作って後日復習できるようにすることです。以下の研究計画の成果は、検証できた範囲から表示に取り込みます。既存の棋力評価、研究の実行順や予算の判断はそれぞれの計画に従います。

## 目的

本書は lisjong ecosystem 全体として、どの能力をどのような依存関係で成立させたいかを示す長期ロードマップです。

本ロードマップは、すべての能力を上から順番に完了させる直列Phase一覧ではありません。基礎契約を共有した上で、game engine、Policy、external execution / observation、AI research、Policy comparison、external benchmark、Visualization / Analysisをそれぞれの責務境界で並行して発展させ、必要な地点で統合します。

個別Issueの実装順序、現在の進捗、完了状態は各repositoryのGitHub Issues / PRsを正本とします。本書にはIssue番号や完了checkboxを原則として持ちません。

[全体戦略](https://github.com/lisbun/lisjong-project/issues/84)に沿い、棋力強化はLearningとHybridに集中します。純粋Heuristicの積極的な単体強化は原則終了し、既存の比較対象と再利用する計算・探索部品を維持します。強さと人の解析・学習を助ける能力を分けて評価します。以下の反復・curriculumは目的に応じた手段です。MVPの固定順序や無人loopの開始条件ではありません。

## Roadmap principles

- 接続可能性と正しさを、AIの強さより先に確立する
- 麻雀ルール、AI判断、external execution / observation、研究用学習・分析、比較評価、可視化を明確な責務境界で分離する
- deterministicな実行条件を早期に確立し、後続の回帰testと比較に利用する
- 外部環境固有の都合をPolicyやengineの内部契約へ漏らさない
- execution / observationとevaluationをArena内でも別責務として扱う
- raw execution data acquisitionとAI feature / training semanticsを分離する
- credentialやprivileged observer dataをPolicy inputへ逆流させない
- 成熟したOSSや強い既存AIはreference / backend / benchmark / toolingとして積極的に評価・利用する
- 成熟したOSSがgame executionやprotocol interoperabilityを既に提供する場合は、同等機能の重複実装を避けて優先利用する
- strong-AI referenceをcanonical designとはみなさず、mechanism-level principleへ分解してlisjong自身のevidenceで検証する
- stable public contract、Policy semantics、repository responsibility、project固有artifact contract、cross-repository dependency directionはlisjong ecosystem側で所有する
- 一度に複数の研究軸を変更せず、原則としてone bounded experiment = one primary research questionを維持する
- cheap metricを最終optimization targetへ昇格させず、reject / triage / prioritizationに利用する
- fixed-protocol hanchan performanceを総合strengthのNorth Starとして維持しつつ、より安価なstate / round-level evidenceで明らかな退化を早期に落とす
- component quality、Policy decision quality、game performanceを別のquality claimとして扱う
- negative / inconclusive / invalid resultも次の研究判断に使えるevidenceとして保持する
- correctnessを確立し、独立validationとregression protectionを行った後に性能を計測し、実測されたbottleneckを最適化する
- 評価対象に対して最小十分なevaluation scopeを選び、必要になった時点でより高コストなscopeへ拡張する
- engine完成をPolicy改善や初期Arena開始の不要な前提にしない
- 比較可能な対象と再現可能なgame実行が揃う前にArena evaluationを過剰構築しない
- 実際の複数execution pathやconcrete consumerが揃う前に、将来backend / runtimeを推測した汎用abstractionを先行設計しない
- Arena外の複数consumerや独立したproduction hosting要件が成立した時点で、共通runtime抽出を再検討する
- Visualization / Analysisのためにproject-wide canonical event schemaを先行設計せず、具体的consumer requirementsから必要なadapter / normalization boundaryを抽出する
- 学習Policyは既存のPolicy contract、execution、evaluation、analysis基盤を可能な限り再利用し、学習専用の別世界を作らない
- 承認済み範囲の決定的な小規模検証を再利用する。旧自律loopの準備・自動昇格は凍結する

## 実装言語

全面Rust化計画は終了しました。既存native必須範囲は維持し、移植と戦術変更を分離します。新規LearningはRust-first / Python-allowedです。

重複するPython計算backendは、仕様から定めた期待値・境界条件・性質検証とPython/Rust境界の契約テストへ検証を移してから段階的に廃止します。Rustの出力そのものを正解根拠にせず、対応wheelを整備し、Rust利用不能時は明示的に失敗させます。PythonのPolicy・学習・実験制御とbindingは、この重複計算廃止とは別の範囲です。

## 既存戦術の変更仮説

以下の頻度・収支による選別は、既存戦術の変更効果を検討するときに用います。MVPや独立した解析研究の一律gateにはしません。

主実験は、改善する判断、損失が生じる仕組み、介入内容、変更頻度、期待効果、検証費用、停止条件を明示した1つの仮説から始めます。Hybridは固定親が担う判断を記録し、学習部品による追加の利益を検証します。

不通過の証拠も残して当該計画を終了します。模倣一致や推定精度だけで棋力改善を認定せず、仮説・費用・次の判断に応じて配分を決めます。

候補の実装後は、必要に応じて実際の判断変更頻度と実行品質をshadow等で先に確認します。頻度の閾値は資源配分のための事前基準であり、棋力改善・統計的検出力の保証ではありません。低頻度で止めた候補について、制約が変更を減らしたという診断だけから、その制約を緩める価値があるとは判断しません。攻撃損失と守備利益などの交換条件を別の仮説として明示し、新しい設計で検証します。

局面fixtureで選択基準の食い違いを再現しても、その到達頻度や収支への悪影響は分かりません。仮説の選定時には、変更する判断の到達頻度を既存の局単位記録やshadow記録から先に見積もり、資源配分の基準に届く見込みがない問いをfixture診断・shadow設計へ進めません。後続shadowでは実際のActionを変更せず、事前固定した代替選択との違いと、速度・保持価値の交換を測ります。proxyやcompletion massを得点・EVへ換算せず、頻度不足や不正時に結果を見て範囲を広げません。

## 開発比較から正式評価へ

開発比較で選別し、統合する改修は別の開発seed・別相手で再確認します。棋力によるStable変更など重要な判断がある場合に独立正式評価を行い、統合候補全体の効果と個別改修の因果効果を区別します。

Heuristicの正式半荘評価は、ルール差分・接続整合・校正を満たしたfirst-party engineの新protocolへ段階移行します。既存の正式証拠は当時のprotocolに保持し、移行で過去結果を再分類しません。標本数は狙う効果・分散・費用から事前固定し、固定半荘数を目的にしません。

学習では検証済みsourceをidentity・hash・検証証跡付きで保持し、該当AI ownerが派生datasetを再生成します。利用条件・承認範囲を守り、変換から保存までの資源を確認して段階的に拡大します。

## How to read this roadmap

長期的な能力の発展は、概ね次の構造で捉えます。

```text
                    Foundation
                  Policy contract
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      Engine Track   Policy Track    Arena Track
                                      /        \
                                     v          v
                         Execution / Observation  Evaluation
                                     |          |
                                     +-----+----+
                                           v
                                 game / analysis data
                                           |
                              +------------+------------+
                              |                         |
                              v                         v
                        AI improvement        Visualization / Analysis
                              |
                              v
                       Learning Policy
```

Engine / Policy / Arenaの各trackは互いの完成を不必要に待たず進めます。

`lisjong` はAI decision coreとして発展し、external environmentへの接続・session lifecycle・raw observation acquisitionはArena側のexecution / observation capabilityとして発展させます。Arena evaluationはそのexecution能力をconsumerとして利用できますが、execution layerへcomparison semanticsを逆流させません。

Visualization / Analysisはread-orientedなconsumer能力として、具体的なdata sourceとconsumer requirementが成立した地点から発展させます。

## Durable AI strengthening loop

AI強化は、思いついたalgorithmを順番に追加する作業ではなく、**cheap evidenceから高fidelity evidenceへ進む反復的なresearch loop**として扱います。

概念上の基本loopは次です。

```text
strong-AI reference / literature / lisjong evidence
                    |
                    v
        mechanism-level hypothesis
                    |
                    v
        one-axis bounded candidate
                    |
                    v
          cheap diagnostic gates
                    |
                    v
      progressively higher fidelity
                    |
                    v
       fixed-protocol hanchan evidence
                    |
                    v
      evidence ledger / interpretation
                    |
                    +--------------------> next hypothesis
```

### Reference-guided, not reference-driven

Mortal、Suphx、C3等の強い既存AIは、次の研究仮説を作るための重要なreferenceです。ただし、強いsystemの構成要素は複数要因の組み合わせなので、採用実績だけから単独要素の因果効果を主張しません。

```text
used by strong AI
    = REFERENCE EVIDENCE

works for lisjong
    = requires LISJONG EVIDENCE
```

具体的なlayerやalgorithm名をそのまま追うより、例えば次のようなmechanism-level principleへ正規化します。

- deterministic Mahjong structureをnetworkに再発見させない
- tile structureを保つinductive biasを与える
- long-horizon outcomeをlearning target / auxiliary signalへ伝える
- offline dataset support外のaction value過大評価を抑える
- public historyをsequentialに統合する
- data scale / population diversityを必要性に応じて増やす
- self-play / historical opponentをpolicy improvementへ利用する

その後、lisjongのcurrent failureや既存artifactへ最も直接的で、かつ最安に切り分けられるprincipleから1軸ずつ検証します。

### One-axis bounded experiment

1つのbounded experimentでは、可能な限りprimary changed axisを1つにします。

例えば次を同一experimentで同時に変えません。

```text
representation
objective
reward
dataset population / scale
network scale
auxiliary heads
self-play population
```

negative resultでも原因切り分けに情報が残る設計を優先します。結果を見てseed、threshold、feature bundle、救済runを追加して同一candidateを延命しません。

### Qualify the scientific task before model training

Hidden-state / auxiliary-supervision experimentでは、**ラベルを技術的に生成できることだけでtrainingを開始しません**。

少なくとも必要に応じて次を分離して確認します。

```text
label path
  同じdecision stateへ正確にhidden truthを結び付けられるか

target support
  intended targetに独立したpositive / negative supportと
  十分なvariation / non-degeneracyがあるか

source / action relevance
  source Policy / teacher / populationが、
  そのhidden conceptが意思決定へ寄与し得る局面と行動を
  十分に生成しているか
```

重要な関係:

```text
many rows
!= many independent examples

correct labels
!= scientifically representative target

target exists
!= teacher actions can express value from that target
```

同一hand / episodeから繰り返し生成されるdecision rowを独立supportとして数えず、hanchan / episode等の自然なcluster単位も確認します。

Source Policyの行動規則がtarget populationをcensorし得る場合、まずsource/support geometryを診断します。結果を見てteacher、population、support threshold、pilot sizeを都合よく切り替えて同じconfirmatory experimentを延命しません。

必要なら、scientific teacher / populationを先に固定したbounded qualification pilotでsupportを確認し、そのpilotは後続のTRAIN / selection / confirmatory evaluationから分離します。

### Multi-fidelity evaluation ladder

総合strengthのNorth Starは、引き続き**fixed-protocol hanchan performance**です。

ただしcandidate iterationのたびに、いきなり最も高価な半荘評価へ進む必要はありません。概念上は次のような段階を使います。

```text
Gate A — player-safe same-state / hand-progression diagnostics
    shanten / ukeire / tenpai progression / teacher disagreement 等

Gate B — low-complexity partial environment
    candidate vs passive / tsumogiri-like opponents
    tenpai / riichi / win / offensive round result 等

Gate C — interactive single-round evaluation
    stronger fixed opponents
    round score EV / win / deal-in / draw outcome 等

Gate D — hanchan evaluation
    overall development strength / North Star
```

重要な関係は次です。

```text
cheap metric
!= final optimization target

cheap metric
= reject / triage / prioritization signal
```

Gate A/Bを通過したことだけで「強いPolicy」とは主張しません。一方、基本的な手牌進行やpassive opponents相手の攻撃能力すら明確に退化しているcandidateは、高価なGate C/Dへ送る前にrejectできる可能性があります。

各proxy自体もvalidation対象とします。同じcandidateについて可能な範囲でcheap / round / hanchan evidenceを併記し、cheap proxyが実際にhigher-fidelity strengthを予測するか継続的に確認します。予測力が弱いproxyにはpromotion / rejection authorityを与えません。

### 手が食い違う局面での分岐評価

半荘比較に進める候補を絞りたいときは、基準となる方策（固定親）と候補が同じ局面で違う手を選んだ場合に、その一手だけを替えて局末まで打ち直す方法を検討します。両者は判断時点で自席から見える情報だけを使います。比較する二つの手には同じ牌山、相手、継続方策を使い、実際の山の再現と観測に合う未知の山の抽出を区別します。

通常打牌、立直、鳴きなどの判断ごとに、手が食い違う頻度と、食い違い1回当たりの得失を分けて示します。全体への寄与を見るときは、一致した判断の差をゼロとして、分岐しなかった対局も集計に残します。同じ卓や共通のseedから生じた判断・打ち直しの相関を考慮します。

この方法で近似できるのは、固定親が訪れた局面での一手の効果です。候補を使い続けたときの局面の変化や半荘成績までは測れません。継続方策を替えても候補の順序が保たれるか、別の開発用半荘の結果と整合するか、計算時間に見合う精度が得られるかを確かめてから、選別に使えるかを判断します。

### Curriculum — basic capability before full complexity

初期Learned Policyでは、最初から麻雀の全能力を同時に獲得できることを前提にしません。

conceptually:

```text
straight hand progression
    shanten / ukeire
        ↓
tenpai
        ↓
riichi / win
        ↓
calling / hand value
        ↓
defense / push-fold
        ↓
opponent belief / hidden-state use
        ↓
placement / long-horizon game utility
```

これは永久に直列で学習するという意味ではありません。current learnerが基本能力を獲得できているかをcheap gateで確認し、複雑なfailureを一度に抱え込まないためのresearch curriculumです。

simple / structural Policyやfinite-horizon search等は、最終teacherや最終Policyでなくても、基礎能力を学習・診断するteacher / comparatorとして利用できます。

### HandBelief as a distinct research axis

HandBeliefはLearned Policy強化の単なる付属featureとして扱わず、lisjong独自の重要な研究軸として並行して発展させます。

```text
Track A — belief quality
    hidden-state prediction / calibration / robustness

Track B — decision value
    beliefを実際のAction選択へ使う価値

Overall Policy strength
    hanchan / game-performance evidence
```

この3つを混同しません。belief estimatorの精度向上だけでPolicy strength向上を主張せず、逆にPolicy側の短期的なnegative resultだけでhidden-state inference研究全体を棄却しません。

例えば打牌の危険度では、役やフリテンを含めてロンできるか、ロンが成立した場合の失点、実際の放銃を区別します。選ばれなかった牌について相手がロンしたかどうかは、実戦の牌譜からは観測できません。

判断への効果は、固定親の採点に予測を加えた場合と、固定親だけの場合で比較できます。選択規則を固定し、調整に使っていない卓で、手が変わらなかった場合も含めて得失を調べます。真の他家手牌を見せた場合の改善幅から、推定を使う場合の改善幅を比例計算しません。推論で予測を使う効果と、学習時に補助課題を設ける効果も分けて確かめます。

将来shared representationやjoint learningを検討する場合も、separate estimator / oracle / classical baseline等でdecision valueを切り分けられる設計を優先します。

### 限定した自動化の設計例（旧自律loopは凍結）

以下は再利用可能な設計の考え方です。実行・課金・自動運用の指示や権限ではありません。

```text
candidate artifact / configuration
        ↓
deterministic cheap gates
        ↓
validated result
        ↓
reject / advance
```

このsmall loopはLLMをhard dependencyにしません。大量反復する部分では、deterministic code、machine-readable artifact、predeclared ruleを優先します。

より大きなloopでは、人間またはLLM / coding agentを、evidence review、next hypothesis selection、bounded experiment design、implementation / review assistance、unexpected failure interpretation等の低頻度・高情報価値の判断へ利用できます。

```text
small loop
    high frequency / deterministic / no LLM required

large loop
    lower frequency / research judgment / LLM-assisted where useful
```

自動Issue生成、automatic merge、fully autonomous researchを初期completion conditionにはしません。

### Scale / remote execution only after measured need

AWS、hosted CI、distributed execution、batch inference、large self-play等はresearch velocityを上げる手段であり、goalではありません。

```text
local bounded loop
    ↓
runtime / storage / manual work measurement
    ↓
actual bottleneck identified
    ↓
smallest justified remote / scale capability
```

always-on infrastructureやgeneric cloud abstractionを先行設計しません。remote computeを導入する場合も、bounded maximum runtime、explicit cleanup、artifact identity、cost visibilityを持たせます。

## Near-term AI improvement capability sequence

AIを継続的に強化するための主要dependencyは、固定Phase番号ではなくpartial orderとして捉えます。

```text
execution sources / objective records / AI analysis
                    |
                    v
             offline analysis
                    |
                    v
        weakness / hypothesis selection
                    |
                    v
        bounded candidate creation
                    |
                    v
          multi-fidelity evaluation
                    |
                    v
          high-fidelity evidence
                    |
                    +--------------------> repeat
```

次のsupporting capabilitiesは、このloopへdata source、observation capability、debugging capabilityを供給します。すべてが完了するまでPolicy改善を止める意味ではありません。

### Resilient live participation

RiichiLab等のlive environmentへ安全に繰り返し参加し、disconnect / transient failureからsafeにre-participateできるexecution capabilityをArena execution / observation側で発展させます。

このcapability自体はPolicy strengthを直接変更せず、real-world opponent distributionからobjective execution dataを取得する入口として扱います。

### Policy decision observability

objective execution observationとPolicy-internal analysisを分離します。

```text
objective execution
    what happened

Policy decision / analysis
    what was selected / computed
```

Policy-owned semanticsをraw execution recordへ暗黙に混在させず、observer追加によってprivileged informationをPolicy decision pathへ逆流させません。

### Consumer-driven replay / analysis boundary

historical replayやdecision inspectionに必要なpersisted data / correlation semanticsは、具体的consumer requirementから抽出します。

project-wide canonical `GameEvent` / `GameRecord` / global decision IDを先行発明せず、live observationとhistorical replayの差分を実consumerから学びます。

### First-party engine execution

`lisjong-engine` をecosystem自身で制御できるdeterministic execution substrateとして利用し、lisjong Policyと接続できるpathを発展させます。

これはRiichiEnv等のexternal backendを置き換える方針ではありません。external backendとfirst-party engineを用途別に併用し、複数pathから共通化の必要性が確認される前にgeneric backend abstractionを作りません。

### Human Play / spectator / replay consumers

Human Play、AI spectator、persisted replay等のhuman-facing consumerは、engine / Policy / durable recordの公開boundaryを利用します。

UI都合でrule、legality、scoring、AI semanticsを再実装せず、live interactionとread-oriented analysisを必要に応じて分離します。

### Multiple execution paths convergence

RiichiEnv、first-party engine、live environment等の複数execution pathが揃った場合、それぞれの実差異を観測してから共通化境界を判断します。

future APIを推測したgeneric `GameBackend` / `EvaluationBackend` 等を先行導入しません。

## Foundation — Stable Policy contract and environment boundary

環境非依存のPolicy contractを基礎として、観測可能な状態だけから合法Actionを決定できる状態を確立します。

この基礎には次を含みます。

- `DecisionContext` を中心とした環境非依存のPolicy境界
- `InternalAction` 等のAI-side Action contract
- deterministicなPolicy実行
- Policy返却値の合法性 / semantic identity validation
- seat-visibleな情報だけをPolicyへ渡す情報境界
- 実行時に利用するPolicy / AI configurationを選択できる能力
- 外部environment固有型をPolicy contractへ漏らさない設計
- environment-facing conversionとAI decision logicを分離できる設計

このFoundationは、engine、Policy改善、Arena execution / observation、Arena evaluationの各trackが共有する契約です。個々の実行環境固有の型やprotocolは共通Policy contractへ持ち込みません。

## Engine Track — First-party game engine

`lisjong-engine` で、日本式リーチ麻雀を指定RuleSetとseedに従って開始から最終結果まで決定的に進行できる状態を目指します。

```text
domain model / deterministic wall
        -> winning / scoring / RuleSet
        -> legal actions / round state transition
        -> round completion / result
        -> settlement / match progression
        -> final score / rank
        -> deterministic full-game driver
```

engine完成はAIの強さを条件としません。合法手生成、状態遷移、和了・点数、round / match進行、最終結果の正しさを優先します。

`lisjong-engine` はPolicyを所有せず、callerが選択した合法Actionを適用してgameを進行する責務に集中します。external-agent integrationやevaluation orchestrationもengineへ持ち込みません。

## Policy Track — AI decision core

各AI ownerが、観測可能な情報だけからActionを選ぶ意味契約を所有します。

長期的には次の複数軸を統合します。

```text
Structural efficiency
  shanten / ukeire / lookahead
             |
             +-------------------+
             v                   v
Hidden-state inference      Value estimation
  remaining tiles            offensive value
  HandBelief                 defensive risk
             |                   |
             +---------+---------+
                       v
              Value / utility-aware
                    decision
```

主な能力:

- 向聴数、受け入れ枚数、lookahead等のstructural efficiency
- remaining tile information、HandBelief等のhidden-state inference
- 打点・offensive score potential
- 守備・安全度・defensive risk
- 立直判断、鳴き判断、押し引き
- offensive / defensive valueを統合したvalue-aware decision
- 将来の順位価値やgame-level objectiveを含み得るutility-aware decision
- stable production Policy / inference semantics
- player-safe feature representation / action vocabulary
- Learning dataset semantics / teacher labeling
- model training / artifact / Learned Policy inference

Expected valueは重要な候補ですが、単一の局収支EVをproject-wideな最終目的関数として固定しません。

hand-crafted Policyはlearned Policy導入後も、baseline、teacher、regression reference、component comparatorとして利用できます。

### 牌効率の段階的な高度化

牌効率は、手牌の構造から計算できる材料を土台とし、公開情報、牌の所在推定の順に利用情報を広げます。論理的・決定的に計算できる材料と、不確実性を伴う推定を区別し、それらをheuristic / ML / NNによる選択へ接続します。

| 段階 | 利用する情報 | 評価する能力 |
| --- | --- | --- |
| 1. 手牌の構造 | 自手・自分の副露 | 向聴数、有効牌、基本的な受け入れ |
| 2. 公開情報による補正 | 自手・河・副露・ドラ表示牌等 | 未見の有効牌枚数、枯れた待ち、手替わり、複数手先の進行 |
| 3. 牌の所在推定による補正 | 公開情報と他家の行動履歴等 | 他家の手牌にある確率・期待枚数、山に残る枚数の推定、それに基づく牌の利用可能性 |

これは能力の発展順序であり、各段階がすべて未実装という意味ではありません。既存のremaining tile inventory、受け入れ・lookahead、belief基盤等は再利用し、実装済み範囲と不足は各repositoryの文書・Issueで確認します。

向聴数は定義を明示した構造上の進行度として扱い、未見枚数や所在推定と区別します。未見枚数は実際の山の枚数ではありません。基本的な受け入れについても、自手・副露等のどこまでを差し引くかをcontractで明示します。段階の追加だけを理由にcanonical向聴数の定義を変更せず、定義変更自体を独立した強化目標にはしません。既存定義と外部referenceとの差は記録し、具体的な判断上の問題が確認された場合に再検討します。

公開情報や所在推定を受け入れへ反映する際は、向聴数による候補の事前除外も評価対象にします。和了牌が残らない聴牌からの向聴戻しや、向聴数を変えずに待ちを改善する手替わりは、単純な向聴改善牌の枚数だけでは評価できません。少数の具体例で候補選別・手替わり・先読みの挙動を確認し、残り枚数の補正だけで解決したとは扱いません。

所在推定では、ツモに使える可能性と、相手が切ることによってロン・鳴きに使える可能性を区別します。推定に基づく一定巡数以内の聴牌・和了確率等を導入する場合も、通常の向聴数とは別の指標として意味を定義します。online判断には合法的な観測情報のみを使い、hidden ground truthはoffline検証に限定します。

各段階の効果は、計算・推定の正確さ、同一局面での判断変化、対局成績、計算時間を分けて確認します。推定精度の向上だけでPolicyの強化を主張せず、可能な限り1つの変更軸ごとに比較します。ルール上の聴牌・立直・和了の合法性はengine側の責務を維持します。

## Arena Execution / Observation Track

`lisjong-arena` では、lisjongをconcrete environmentへ接続し、executionを観測・記録する能力をevaluationから分離したlayerとして発展させます。

```text
external / local environment
          |
          v
execution / observation
          |
          +--> Policy-visible projection -> lisjong Policy
          |
          +--> raw execution data
```

主な能力:

- environment-specific integration
- external / local runner / client
- RiichiLab等へのlive participation
- matchmaking / session lifecycle
- repeated / continuous participation
- retry / backoff等のexecution resilience
- execution profile / credential source resolution
- protocol trace
- raw game record / objective event取得
- environmentへ実際に送信・適用したActionの記録
- Policy contractとexternal Observation / legal Actionのsafe conversion

このtrackはAI判断ロジック、麻雀rule、Policy performance metric、comparison protocolを所有しません。

raw execution dataとAI意味付けを分離します。privileged offline / ground-truth dataをonline Policy inputへ混ぜず、Policy-internal analysisをobjective raw recordへ暗黙に混在させません。

## Learning / Arena Evaluation Track

今後の学習・予測は `lisjong` に集約します（[ADR 0014](decisions/0014-consolidate-ai-development-in-lisjong.md)）。進行中のT1は従来の担当のまま完了させます。Arenaは、移すまでの間、既存のsource生成と棋力評価を担います。

```text
Arena execution / observation
        ↓
versioned player-safe source record
        ↓
AI owner
    feature / dataset / teacher
    training / artifact / inference
        ↓
Arena evaluation
        ↓
validated game-strength evidence
```

最初からgeneric ML platformを作らず、offense foundation、defense、calls、value / placement、opponent-state representation等のconcrete use caseから必要なcapabilityだけをcanonicalizeします。

既存Arena-local dataset / trainer / checkpoint / diagnosticsはreference / historical implementationとして扱い、bulk migrationを行いません。既にlockされたscientific workloadはhistorical identityを維持したまま完了させられます。

Arena Evaluation layerはPolicy / game performanceを再現可能な条件で比較・評価します。specific protocol、seed / seat rotation、sample size、metric、confidence interval、artifact schemaは`lisjong-arena`側のpurpose-specific contractへ委ねます。

### Development evidence

局面・判断・局単位の証拠は診断・候補選別に使います。学習指標の定義は該当AI、実行populationの来歴は実行ownerの責務です。

### Hanchan / external evidence

総合的なgame performance、順位状況、親番、連荘、南場、オーラス等を含むstrength claimにはhanchan-level evidenceを利用します。

Mortal等のexternal competitorは重要なreference / benchmarkになり得ますが、external benchmarkをcandidate searchの唯一の評価器にはしません。

## Evaluation quality layers

component correctness、Policy decision quality、game performanceは異なる評価対象として扱います。

```text
Component quality
       -> Decision quality
       -> Game performance
```

例えばHandBelief accuracyの向上と、HandBelief-aware Policyの対局成績向上は別の主張です。

概念的なownershipは次の通りです。

```text
Stable AI component semantics
    -> component owning repository

Experiment-local measurement / training
    -> bounded research owner repository

Policy / game evaluation
    -> lisjong-arena evaluation

Live / standalone participation
    -> lisjong-arena execution / observation
```

## Visualization / Analysis Track

長期的なecosystem能力として、対局状況・牌譜・AI意思決定過程を観察、再生、分析できる状態を目指します。

```text
Game / analysis data
        |
        +-> replay
        +-> live spectator
        +-> Policy analysis overlay
        +-> decision debugging
```

Visualization / Analysisはread-orientedなconsumerとして位置付けます。

共通 `GameEvent` 等のproject-wide canonical event schemaを先に発明せず、first-party engine、external environment、Arena execution / observation、durable records等の具体的sourceとconsumer requirementからadapter / normalization boundaryを抽出します。

## Learning Policy

[Learning方針](https://github.com/lisbun/lisjong-project/issues/74)に沿い、利用条件を確認したRiichiLab公開牌譜を主なデータ源とします。牌譜で実際に選ばれた手をまねる方法と、強豪AIに同じ局面を提示して直接教わる方法を比較候補にします。教師の系統と利用条件を記録し、外部AIから直接蒸留したモデルは独自版と分けます。少量データで通常打牌を学ぶ場合も、保存・再読込、合法候補の採点、半荘完走と解析までを一貫して試します。対象外の判断を担う固定親と、学習した部分の寄与を区別します。

学習データの量、モデルの大きさ、手牌・河・副露の表現を変えるときは、それぞれの効果を分けて調べます。萬子・筒子・索子の入れ替えは、学習時のデータ拡張と推論時の平均を区別します。複数モデルを組み合わせる場合は、構成モデルを揃えて混ぜ方を比較し、推論時間と判断の改善を併記します。

確定計算、参考予測、実際に選択に使った評価を分け、模倣スコアを確率や収支と混同しません。Hybridも選べます。技術的な純粋性や既存L2aの延長を要求しません。

`lisjong` coreはML framework非依存を維持し、training / learned inferenceはoptional dependency + lazy importとします。weights / checkpointはrepository外artifactとし、load時はidentity不整合をfail closedします。

既存のPolicy contract、execution / observation、round / hanchan evaluation、artifact provenanceを可能な限り再利用し、Learning専用の別系統game runtimeを作りません。

teacher agreementやtraining lossだけをstrength claimにせず、intrinsic capability metricとArena game-strength evidenceを分離します。training / data-collection rolloutとformal strength-evaluation rolloutも同一責務として固定しません。

学習アルゴリズム、model形式、self-play方式、長期compute hostingをproject-wideに先固定しません。concrete consumerと実測上の必要性から順に決めます。

### 行動価値学習を選ぶ場合の設計例

シミュレーション結果を目標にする場合は、小さなモデルと限定した判断種別から成立性を検討できます。
online RL、TD学習、大規模NNの採用は、具体的な必要性と費用の確認後に決めます。

価値の意味には比較行動だけでなく、その後の継続方策、相手、終端、報酬を含めます。
単発の分岐収支を期待値や最適行動の正解とせず、同じ完全状態の決定的再実行を独立標本として数えません。
局収支と半荘順位の目的差も明示します。

同一卓の全席・全局・派生物や、同一seedに由来する比較対象を同じ分割に置きます。別の開発でモデルや手法の選択に使った対局も照合し、開発で見たデータを独立評価へ流用しません。
source/support、未使用データでの予測・判断の改善、凍結Policyの別seed/別相手での強さを段階的に確認します。
予測誤差の減少だけで棋力向上を認定せず、有限のモデル選択・予算・停止条件を事前に固定します。
個別の負の仮説を条件変更で救済することと、新たな学習問題を設計することを区別します。

同じ山での対比較で差の分散が小さくなっても、その差を公開情報から予測できるとは限りません。
小規模pilotで分散・費用・データ品質を確かめてから規模を固定し、未使用データでの主出口を1つに定めます。
1判断だけを替える介入は差が小さく出やすいため、検出したい効果と予算の釣り合いを設計時に確認し、
主出口を通過しなければその設計での実験を終了します。

## OSS / external ecosystem and validation strategy

成熟した外部実装は、用途を区別した上で積極的に評価・利用します。

- **Reference**: correctness comparison / design principle extraction
- **Backend**: computation / simulation / evaluation
- **Benchmark**: external agent / environment
- **Tooling**: replay / visualization / development support

external benchmark、simulation、game execution、protocol interoperability等に必要な能力を成熟したOSSが既に提供する場合は優先利用を検討します。同等機能をecosystem内で無目的に再実装しません。

一方、外部OSS固有の型・API・内部設計をproject-wide stable contractへ直接漏らしません。

correctnessとperformanceは概ね次の順で扱います。

```text
Correctness baseline
        -> independent validation
        -> regression protection
        -> performance instrumentation
        -> actual bottleneck identification
        -> algorithmic / duplicate-work optimization
        -> backend optimization or replacement
```

## Runtime / compute extraction trigger

独立runtime、remote executor、AWS、distributed system等は先行作成しません。

次のようなconcrete requirementが成立した場合に再検討します。

- operator-local executionがactual iteration bottleneckになった
- evaluation / generation runtimeがbounded hosted jobへ移す価値を持つ
- candidate artifact delivery / retentionを共通化するconcrete needが生じた
- 24/7 production hostingが必要になった
- Arena外の複数consumerが同じruntimeを必要とする
- self-play throughputがselected research stepのblockerになった

抽出・scaleは実consumer / measured bottleneckを根拠に行います。

## Ordering constraints

本ロードマップ上で重要な順序制約は、直列Phase番号ではなく次の依存関係として扱います。

- Policy contractはPolicy改善と複数環境接続の基礎になる
- correctness baselineを確立し、独立validationとregression protectionを行ってから性能最適化へ進む
- Engine TrackはAIの強さとは独立して正しさを完成させる
- Policy TrackとArena execution / observationはfirst-party engine完成前でも進められる
- Arena Evaluation Trackの初期比較はfirst-party engine完成前でも進められる
- new research candidateは可能な限りone changed axisで設計する
- candidate evaluationは最小十分なcheap evidenceから開始し、必要なcandidateだけhigher fidelityへ進める
- cheap proxyはNorth Starを置き換えず、proxy自体のpredictive valueも継続評価する
- overall strength claimではfixed-protocol hanchan performanceを重視する
- external benchmarkはgame-level strategy完成を必須gateとしない
- Learning Policyは再現可能なPolicy comparisonを再利用し、teacher agreementだけをstrength claimにしない
- HandBelief component qualityとdecision value / game strengthを分離する
- remote execution / AWS / self-play scaleはmeasured bottleneckが出てから具体化する
- generic backend / runtime abstractionは複数の実execution pathやconcrete consumerが揃ってから判断する
- Visualization / Analysisの共通境界は具体的なsource / consumer requirementsから抽出する
- LLMは高頻度small loopのhard dependencyにせず、research judgmentを担うlarger loopで必要に応じて使う

## What does not belong here

次の情報は本書では管理しません。

- 現在作業中のIssue番号
- Issueごとのacceptance criteria
- PRの状態
- 「次は#XX」のような直近作業順序
- release日程の推測
- 未確定な内部APIやpackage構成
- 特定OSSのversionや具体adapter / wrapper仕様
- AABB / ABBB等の具体的なevaluation protocol
- individual experimentのseed / threshold / artifact identity
- specific candidateの現在のclassification
- 未検証のproject-wide canonical event schema
- 既存Adapter / runner / trace contractのmigration進捗

具体的なPolicy、reference system、evaluation gateを例示することはありますが、current implementation statusやexact protocolは各repository / Issueを正本とします。

## Updating this roadmap

本書は、個別Issueが完了するたびには更新しません。

ecosystem全体の到達目標、track間の依存関係、AI strengthening loop、evaluation strategy、research governance、repository責務境界、long-term execution / compute strategyなど、**方向性が変わった場合に更新します**。
