# Architecture

## 目的

本書は lisjong ecosystem 全体のrepository責務、repository間の依存方向、横断的な責務境界を定める正本です。

各repositoryの内部構成・公開API・実装詳細は各ownerの設計文書を参照します。
現在の作業内容・進捗・完了状態はGitHub Issues / PRsを正本とし、本書には重複して記録しません。

historicalなrepository boundary decisionは `docs/decisions/` のADRへ残しますが、現在のtarget architectureは本書を正本とします。

## Repository responsibilities

### `lisjong-project`

横断設計、採用方針、重要判断と承認境界を管理します。現行判断と旧ADRの適用範囲は[ADR 0012](decisions/0012-independent-ai-development-and-evidence-based-adoption.md)、中心目標とStudy・Playの責務は[ADR 0013](decisions/0013-study-centered-goal-and-ownership.md)、今後のAI開発の集約先は[ADR 0014](decisions/0014-consolidate-ai-development-in-lisjong.md)に従います。

### `lisjong-learning`

進行中のT1（[#155](https://github.com/lisbun/lisjong-project/issues/155)）を完了または中止まで担当します。その後は履歴として残し、新規開発をしません。使う部分はT1の終了後に `lisjong` へ移します（[#175](https://github.com/lisbun/lisjong-project/issues/175)）。推論に使った評価と参考予測・確定計算の区別は維持します。

### `lisjong`

今後のAI開発の集約先です。共通計算、牌譜の復元、正解作成、学習・予測、今後の対局比較を担います。まだ移していない部品は、移すまでArenaの既存の実装を使います（段階は[#175](https://github.com/lisbun/lisjong-project/issues/175)）。内部の依存方向は[ADR 0014](decisions/0014-consolidate-ai-development-in-lisjong.md)に従います。

局面解析の共通基盤として、判断時点の構造・受入・安全根拠を候補ごとに提供することを主な開発目標とします。Heuristicの判断・探索と既存AI契約、共通計算、既存Learning資産を所有します。[全体戦略](https://github.com/lisbun/lisjong-project/issues/84)に従い、単体強化は原則終了し、保守と具体的なHybrid・解析用途に必要な部品開発を担います。以下はこの範囲の例です。

主な責務:

- Policy / AI戦略
- `DecisionContext` / `PolicyInput` / `InternalAction` 等のAI-side contract
- 向聴数、受け入れ枚数、牌効率、HandBelief、value / risk等のstable AI semantics
- model-facing feature representation / action vocabulary
- Learning用 dataset semantics
- teacher / label generation
- model architecture / training objective / trainer
- model artifact / checkpoint identity
- Learned Policy inference / learned estimator
- Learning objective固有のdiagnostics / intrinsic metric definition
- component correctness / physical-validity semantics

中心的な境界は次です。

```text
DecisionContext / PolicyInput
        |
        v
Heuristic / Learned Policy
        |
        v
InternalAction
```

既存Learningのtraining entry pointも `lisjong` に残します。外部対局への接続はArenaが担当します。正式棋力評価も、比較の部品を移すまではArenaが担当します。

`lisjong` core（Policy contract / hand evaluation / belief / action vocabulary等）はML framework非依存を維持します。ML runtimeはoptional dependency + lazy importとし、weights / checkpointはrepository外のoperator-owned artifactとして扱います。model artifactはimmutable snapshotとし、arbitrary factory / callableを復元せず、identity不整合はload時にfail closedします。

RiichiEnv / RiichiLab固有型、WebSocket、credential、matchmaking、retry / reconnect、continuous participation、game record persistence等のexecution concernをPolicy / Learning contractへ持ち込みません。

### `lisjong-engine`

`lisjong-engine` は、与えられたActionに従って日本式リーチ麻雀を正しく進行し、対局結果を生成する **first-party game execution substrate** を担当します。

主な責務:

- 牌、手牌、山、河、副露等のドメインモデル
- game / round / turn状態管理
- 合法手判定・合法手生成
- 和了、役、符、点数
- 鳴き、立直、流局、本場、供託、連荘
- 東風戦・半荘等のgame / match進行
- 最終点数・順位
- `RuleSet`
- deterministicなseed管理
- player-visible observation / public action boundary
- external selectorから利用可能なdeterministic execution boundary
- engine固有component / rule correctnessのvalidation

`lisjong-engine` はPolicy、AI戦略、学習、human-facing UI / input handling、外部AI hosting、RiichiEnv / RiichiLab固有integration、evaluation orchestrationを持ちません。

誰がActionを選ぶか、どのように人間へ表示・入力させるか、複数trialをどう評価するかはconsumer側の責務です。

### `lisjong-arena`

`lisjong-arena` は、AIをconcrete environmentで **実行・観測** し、controlled conditionで **比較・評価** するrepositoryです。

担当は、過去の実験と再現、seedの記録、外部対局への接続（今後のbotをつなぐために必要な最小の変更を含む）、進行中のT1と、残す機能の保守です。それ以外の新規開発はしません。以下は、既存の経路と、`lisjong` へ移すまで使う部品の責務です。

target responsibilityは次の2本柱です。

```text
Execution / Observation
    what happened
        |
        v
player-safe / objective evidence
        |
        +------------------------------+
        |                              |
        v                              v
AI owner                         Arena Evaluation
builds the candidate             measures the candidate
```

#### Execution / observation

主な責務:

- RiichiEnv / RiichiLab / first-party engine integration
- local / external runner、matchmaking、session lifecycle
- retry / reconnect / backoff等のexecution resilience
- protocol trace / durable game record
- environmentへ実際に送信・適用したActionの記録
- external representationからlisjong-owned Policy contractへのprojection
- Arenaが実行するpopulationのseed / seat / allocation provenance
- reusable player-safe source-record schemaとversioned read/write contract

reusable source recordは、PolicyInput相当のplayer-safe observation、legal actions、selected / applied action、source provenanceを保持し、feature tensorやtraining objective固有labelをcanonical sourceにしません。該当AI ownerがfeature / datasetを再materializeできることを境界条件とします。

#### Evaluation

主な責務:

- Policy / agent matchup
- evaluation用seed集合とdeterministic seat rotation
- raw result収集
- evaluation artifact / provenance
- statistical comparison
- formal holdout / adoption evidence
- external benchmark
- evaluation固有diagnostics

Evaluationはexecution / observationをconsumerとして利用しますが、評価結果を見てtraining conditionを暗黙に変更しません。

#### Existing Arena Learning implementation

既存のArena-local dataset / trainer / model / checkpoint / diagnostic implementationは、historical experimentまたは既にlockされたin-flight workloadとして残してよいものとします。これは新しいcanonical ownershipを意味しません。

```text
existing Arena experiment
    = historical/reference implementation

new canonical Learning capability
    = lisjong
```

既存Arena implementationからは、invariants、failure modes、provenance requirements、scientific guardrailsを抽出して再利用します。bulk code migrationやArena code deletionをarchitecture変更の完了条件にしません。

現在すでに成立しているArena AWS execution surfaceは、#331 / #332等のconcrete workloadをhostできます。ただし、all training / all rollout hostingをArenaの恒久責務にはしません。

### `lisjong-study`

本人が対局後に牌譜を選び、振り返りから復習まで進める学習アプリケーションです。[打牌研究室の公開計画](study-roadmap.md)で利用体験と到達条件を定めます。

- Studyは半荘内の判断の抽出・解析依頼・比較、教材としての採否、スキル分類、問題・解説、復習と成長の記録を所有します。Playの再生・描画を利用し、PlayがStudyや個人の履歴に依存しない方向を保ちます。
- 一判断ごとの独立した解析結果、Policyの選択、実際に使った中間値を区別します。後から計算した受入差をモデルの内部理由とは断定しません。学習モデルの意味と推論は `lisjong` に置き、Studyで再定義しません。
- まず版付きの記録を介して連携します。原本・席・判断段階・席別観測を照合し、対象が合わない解析は結合しません。使うキーと、記録にない項目の扱いは[照合手順](study-roadmap.md#最初の横断作業)で定めます。全卓の原記録をそのまま教材に埋め込まず、推論前に未来と他家の非公開情報を除きます。
- Arenaの既存レビュー記録を入力候補に、engineの席別観測と各形式の不足情報を調べます。外部牌譜の復元や半荘一括解析の共通部分は、PlayとStudyの両方で必要になる処理を確認してから配置を決めます。教材を解く環境に研究用の実行環境を要求しません。
- 固定した観測・候補別情報・選定規則・スキル辞書・テンプレートから基本教材を再生成します。事実の根拠がない場合や同点を扱えない場合は出題を保留します。生成AIによる再選定や指導は任意で、外部送信は既定で無効です。
- 基本教材、解析結果、人の編集・生成AIの補足、個人履歴を分離します。再生成で編集を上書きせず、設問の固定IDと改訂版で履歴を照合します。個人データと配布用の合成例を分けます。

Studyの生成時は、検証済みの記録から判断時点の情報だけを取り出し、独立解析（PositionAnalysis案）を結合します。PolicyDecisionは選択、AnalysisTraceは実際の処理の記録です。独立解析がない欄を選択確率や実戦結果で埋めません。実戦手は出題用の比較を作った後に、答え合わせ用として付けます。

### `lisjong-play`

`lisjong-play` は、牌譜再生・局面可視化を主目的とします。卓・巡目移動・候補比較の表示をStudyから再利用できるようにし、既存の人間対局と観戦を維持します。

主な責務:

- human seat assignment
- human-facing state / action presentation
- human input
- action selection UX
- confirmation / interaction
- CLI / GUI presentation
- Human Playに必要なminimum session orchestration
- spectator / replay等のread-oriented presentation where concrete requirements justify it

Human decisionは `lisjong-engine` のplayer-safe public boundaryを直接利用します。

```text
SeatObservation
+
ActionDescriptor[]
        |
        v
Human selector
        |
        v
selected ActionDescriptor
```

Human choiceを `PolicyInput` / `DecisionContext` / `InternalAction` / `execute_policy()` へ通しません。
game / round / turn state、legal actions、reaction priority、scoring / settlement、round / match progression、terminal conditionsは引き続き `lisjong-engine` が所有します。

AI seatを含むHuman Playでは `lisjong` Policyをconsumer側から利用します。必要なbridgeを既存ownerからreuseし、presentation都合でAI-side semanticsやengine semanticsを複製しません。

## Execution paths

Arena execution / observationは、external environmentだけでなく、利用可能なfirst-party engineを含むconcrete execution pathへlisjong Policyを接続できます。

ただし、複数pathが存在することだけを理由にproject-wide generic backend abstractionを先行設計しません。

### First-party game execution

`lisjong-engine` は、ecosystem自身が完全に制御できるfirst-party execution pathを提供します。

```text
execution / integration consumer
          |
          +----> external game environment
          |
          +----> lisjong-engine
                     first-party execution
```

RiichiEnv等は高速simulation、external ecosystem interoperability、独立実装との比較等に利用できます。
`lisjong-engine` はdeterministic reproduction、controlled scenario、Human Play等のconsumer requirementへ利用できます。

どちらか一方をproject-wideな唯一のexecution backendとして固定しません。

privileged engine-owned truthをoffline validationで利用する場合も、Policy-visible stateへ逆流させません。

### Policy-vs-Policy development evaluation

```text
lisjong-arena evaluation
        |
        v
Arena execution / observation
        |
        v
selected game environment
        |
        v
lisjong Policy
```

selected game environmentはexternal environmentでも `lisjong-engine` のfirst-party pathでも構いません。

### Learning / research execution

Arena等のproducerが観測・合法手・選択/適用行動・来歴をversioned sourceとして保存します。AI ownerが特徴量を再構築し、目的別ラベル・学習・推論を管理します。tensorだけを汎用sourceとせず、未知schemaやidentity不一致は拒否します。学習専用truthは推論から分離します。評価のための対局・観測・比較はArenaが担当します。

### Live / standalone participation

RiichiLab等へlisjongを参加させるproject-owned entry pointはArena execution / observationが担当します。

接続・session lifecycle・matchmaking・retry / reconnect・continuous participation・protocol trace等はAI decision coreから分離します。

### Mixed-agent external benchmark

Mortal等のexternal competitorを含むbenchmarkでは、Arenaが選択したOSS execution environment等をorchestrateしてよいものとします。

```text
                  lisjong-arena
                       |
              execution environment
                   /         \
                  v           v
          lisjong seat   external competitor
```

この場合でも、ArenaがlisjongのPolicy判断ロジックや麻雀ルールを複製してよいことを意味しません。

## Dependency direction

以下は既存経路です。今後のAI開発は `lisjong` に集約するため、新しいリポジトリ間の依存を増やしません。`lisjong` の牌譜の復元と対局比較は、追加オプションとしてRiichiEnvを利用できます。AI coreからArenaへの実行時逆依存・循環依存、任意import、credential共有、private実装の無断公開を認めません。

```text
lisjong-arena -> lisjong
lisjong-arena -> lisjong-engine
lisjong -> lisjong-engine
lisjong-play -> lisjong-engine
lisjong-play -> lisjong
lisjong-play -> lisjong-arena

lisjong-engine -X-> lisjong
lisjong-engine -X-> lisjong-play
lisjong -X-> lisjong-arena
```

`lisjong-arena -> lisjong` は、stable Policy / feature / belief / value semanticsをconsumerとして利用する方向です。historicalなArena-local Learning codeが存在しても、`lisjong -> lisjong-arena` の逆依存を作りません。

`lisjong-arena -> lisjong-engine` はfirst-party execution backend利用のために許可します。Arena固有のevaluation semanticsやlisjong-owned Learning semanticsをengineへ持ち込みません。

`lisjong-play -> lisjong-arena` は、Arena-owned bridge等をconcrete consumerとしてreuseする場合に許可しますが、Arena evaluation semanticsをHuman Playへ持ち込むことを意味しません。別のnon-Arena consumerも同じbridgeを必要とする等のconcrete needが生じた場合にplacement / extractionを再評価します。

Studyの追加経路案は次のとおりです。矢印は利用側から提供側へ向けています。提供側からStudyへの逆依存は認めません。

```text
lisjong-study -> lisjong-play
lisjong-study -> lisjong
lisjong-study -> lisjong-arena

lisjong-engine -X-> lisjong-study
lisjong -X-> lisjong-study
lisjong-learning -X-> lisjong-study
lisjong-arena -X-> lisjong-study
lisjong-play -X-> lisjong-study
```

- 生成時は Study → Play の卓素材、Study → lisjong の候補解析、Study → Arena の版付き記録。ファイルで受け取れる部分はパッケージ依存を増やしません。
- 復習時は静的HTMLと端末内の履歴だけで完結します。個人用保管庫への依存は作りません。
- Arenaの記録全体やPlayの答え合わせ付き表示データは解析入力に使いません。[照合手順](study-roadmap.md#最初の横断作業)に従います。

`lisjong-project` はdocumentation / coordination repositoryでありruntime dependency graphには含めません。

## External ecosystem boundary

成熟したOSSや外部実装は、reference、backend、benchmark、toolingとして積極的に評価・利用します。

external benchmark、simulation、game execution、protocol interoperability等に必要な能力を成熟したOSSが既に提供している場合は、それを優先的に評価し、同等機能をecosystem内で無目的に重複実装しません。

ただし、project-wide stable contract、Policy semantics、repository responsibility、project固有artifact contract、cross-repository dependency directionはlisjong ecosystem側で所有します。

外部OSS固有の型・API・内部設計を上位contractへ直接漏らしません。

correctness validationで複数実装を比較する場合は、実装系譜・algorithm・backend等が十分に独立していることを確認します。同一backendを薄くwrapした複数実装を独立referenceとして数えません。

複数実装のagreementは強いevidenceになり得ますがproofとは扱いません。差異が発生した場合も多数決をoracleとせず、semantic difference、rule configuration、bug、unsupported case等を調査します。

## 言語と配布

新規LearningはRust-first / Python-allowed。全productionのRust移行は終了し、既存のnative必須範囲・対応wheel・exact pinは維持します。最適化は正しさと独立検証を確保してから実測に基づいて行います。言語や実行場所で責務を変えません。

移植と戦術変更を分離します。Python版との一致は移行中の比較証拠とし、恒久的な正解oracleや全評価の全対局比較を必須にはしません。重複計算はconsumer・対応wheel・fallbackを棚卸しし、仕様由来の期待値・境界条件・性質・binding契約の検証へ移した処理から廃止します。Rustの出力をそのまま期待値の正当化に使わず、Rust利用不能時は明示的に失敗させます。PythonのPolicy・学習・実験制御・bindingは重複計算廃止と別の範囲です。各段階の高速化は必須とせず、時間・メモリ・配布・障害時動作を測定します。固定済み実験のcontractと過去artifactの検証可能性を維持し、Arena側のgateは明示的に整合させます。根拠は [ADR 0010](decisions/0010-rust-production-python-research.md) を参照してください。

## Evaluation substrate transition

Heuristicの重要な正式判断は[engine移行方針](engine-evaluation-transition.md)を参照します。既存証拠を新protocolの証拠として扱いません。

## Learning and evaluation ownership

component correctness、Learning objective固有metric、Policy decision quality、game performanceは別のclaimとして扱います。

```text
Stable AI semantics / canonical Learning capability
    -> 該当AI owner

Learning objective / intrinsic metric definition
    -> 該当AI owner

Arena-executed population / rotation / seed provenance
    -> lisjong-arena

Policy / game performance evaluation
    -> lisjong-arena（比較の部品を移した後は lisjong）

External benchmark
    -> lisjong-arena
```

intrinsic metricがinteractive executionを必要とする場合は、definition / execution / artifactを分離します。

```text
metric definition / semantic threshold
    -> 該当AI owner

population / execution / rotation / seed
    -> execution owner
    -> formal Arena evaluationなら lisjong-arena

artifact
    -> producerが書き、schema ownerを明示
```

既存HandBeliefと、待ち読みなど今後の推定の意味は `lisjong` が所有します。進行中のT1は `lisjong-learning` に残します。予測・実際の判断・対局の改善は別の主張です。

historical Arena experimentのartifact / identity / evidenceは、その時点のprovenanceを維持し、ownership変更を理由に遡及改名・再指定しません。

## 採用と開発

各AIのStableはユーザーが採用する基準版、DevelopmentはAIが指定・更新・切り戻し可能な候補です。理由・証拠・exact identity・未確認点を既存Issue / PRと各ownerのPolicy状態へ残します。既存L2aの記録はlisjongに残します。固定baselineは長期比較、稼働版は個別承認したdeploymentです。

棋力によるStable変更には目的に合う独立正式評価を行います。同名mainとの同一性を確認できなければ主張を限定します。Overall・Leader・必須family分類は廃止し、自律運用を凍結します。Hybridも親と学習の寄与を区別し、既存protocolの受理条件は変えません。

## RiichiLab external strength registry

RiichiLab ranked Ratingは、Arenaのcontrolled / reproducible strength evidenceとは別の **external live benchmark** として扱います。

```text
Arena
    fixed protocol / direct comparison / reproducible evidence

RiichiLab
    live matchmaking / changing population / ecosystem-relative signal
```

両者を単一scoreへ合成せず、一方の結果で他方を自動上書きしません。

RiichiLab registryのrecord単位はPolicy表示名ではなく、exact behavioral deploymentです。少なくともPolicy identity / source revision / behavior-affecting configurationまたはcheckpoint、RiichiLab bot identity、deployment boundary、post-deployment game count、Rating observation、execution-quality evidenceを一体として扱います。

v1のpost-deployment exposureは運用上のmaturityとして次に分類します。

```text
0-49 games      PROVISIONAL
50-99 games     PRELIMINARY
100-199 games   STABLE
200+ games      MATURE
```

これらはtrue skillの統計的保証ではありません。threshold semanticsを変更する場合はrevisionを明示し、historical recordへ黙ってretroactiveに適用しません。

各deploymentの最初の200 post-deployment ranked games到達直後のRatingをcanonical snapshotとし、後続のcontinuous live Ratingと分離します。peak Ratingやresult-drivenなendpoint延長をcanonical recordに使いません。

RiichiLab側でranked gameとして成立してRatingへ反映された対局は、DC / timeout / default action等があってもexposure countから除外しません。Policy execution qualityはCLEAN / DEGRADED / CONTAMINATED等の別evidenceとして保持し、取得できないquality情報を推測しません。

bot slotの再利用を許容しますが、new deploymentの`games_since_deployment`は0から開始し、server-side Rating carry-overをfresh independent initializationと同一視しません。可能なら`rating_at_deployment`を保存し、欠損時に独自補正や再構築を行いません。

長期inactivity等により追加gameなしでもdisplay Ratingが動き得るため、Rating observationにはgame countとobservation timeを併記します。no-game Rating movementだけをPolicy regressionとは解釈せず、historical canonical snapshotを後日のdisplay変化で上書きしません。

Responsibility boundary:

```text
lisjong-project
    registry semantics / project-level representation

lisjong-arena
    RiichiLab execution / observation
    durable per-game provenance
    bounded acquisition / analysis tooling when justified

lisjong
    stable Policy behavior identity / implementation
```

実戦ratingだけではStableを更新しません。

## Execution data, AI improvement, and Visualization / Analysis boundary

external environmentから得るraw execution dataと、それを研究・評価・可視化へ利用する意味付けを分離します。

```text
first-party engine / external environment / live integration
                       |
                       v
          Arena execution / observation
                       |
               raw execution data
                 /          \
                v            v
       Arena evaluation      reusable source record
                                  |
                                  v
                            AI owner
                                  |
                                  v
                         candidate / artifact
                                  |
                                  `----> Arena evaluation

Policy decision / analysis data --------+
Arena result / provenance / artifact ---+--> analysis / viewer consumer
```

Arena raw execution dataには、例えば次を含められます。

- raw game record
- protocol trace
- objective execution event
- seat-visible observation record
- environmentへ実際に送信・適用したAction
- game result

一方、shanten / ukeire値、HandBelief、候補評価、選択理由等のAI内部analysisをexecution recordへ暗黙に混在させません。必要な場合は別channel / typed payloadとして扱い、そのstable semanticsはproducer ownerに残します。

### Visibility / secret boundary

```text
runtime credential / Authorization information
        -X-> trace / game record / evaluation artifact

privileged offline / ground-truth data
        -X-> online Policy input

privileged execution observation
        -X-> Policy decision path
```

- token、Authorization header等のsecretをtrace / game record / artifactへ保存しない
- offline researchで利用可能なhidden ground truthをonline Policy inputへ逆流させない
- privileged observer informationをPolicy-visible stateへ追加しない
- execution / observationの追加がPolicy選択へ干渉しない境界を維持する

Visualization / Analysisは、対局状況・牌譜・Policy意思決定過程・evaluation / research resultを観察、再生、分析するread-oriented consumer能力として扱います。

project-wide canonical event schemaを先行要件とせず、concrete consumer requirementから必要なadapter / normalization boundaryを抽出します。

原則:

- viewerは麻雀ruleを所有しない
- viewerはPolicy decision logicを所有しない
- viewerはArena evaluation / training protocolを所有しない
- GUI都合の型をengine / Policy contractへ逆流させない
- viewerの停止や失敗がgame execution / Policy decisionへ影響しない設計を目指す
- liveとreplayで共通化可能なpresentation semanticsは再利用する
- early canonical `GameRecord` / `ViewerState` schemaを推測で固定しない

### Human Play boundary

Human Playのphysical ownerは `lisjong-play` です。

```text
lisjong-play
        |
        | SeatObservation
        | ActionDescriptor[]
        | selected ActionDescriptor
        v
lisjong-engine
```

`lisjong-play` はhuman seat assignment、人間向けstate / action表示、input、selection UX、confirmation、CLI / GUI presentation、必要なsession orchestrationを所有します。

game state authority、合法手、reaction priority、精算、終局条件等は `lisjong-engine` が所有します。

AI seatを含む場合はconsumer側が `lisjong` Policyを利用し、`lisjong-engine -> lisjong` の逆依存は作りません。

## Runner responsibilities

「runner」は異なる責務を指し得るため、次を区別します。

```text
game runner
    -> lisjong-engine

integration runner / client
    -> lisjong-arena execution / observation

training entry point
    -> 該当AI owner

training execution host
    -> concrete workload owner / existing Arena operational surface when explicitly reused

comparison runner
    -> lisjong-arena evaluation（部品を移した後は lisjong）
```

### Game runner

ゲーム状態を所有し、Actionを適用してround / matchを進行します。合法手・終了条件・結果生成はengine側の責務です。

### Integration runner / client

RiichiEnv、RiichiLab、first-party engine等へlisjong Policyを接続します。外部Observation / Action表現とPolicy contractの境界、およびsession lifecycleを扱いますが、麻雀ruleやPolicy判断ロジックは再実装しません。

### Training entry point / execution host

Learningの意味・dataset解釈・学習目的・training entry pointは各AI ownerが管理します。

実際のcomputeをどこでhostするかは別のoperational concernです。既存Arena AWS surfaceをconcrete workloadで再利用できますが、これをproject-wideな恒久hosting責務にはしません。future hosting ownerは具体的なconsumer / operational needが生じた時点で決めます。

### Arena / comparison runner

複数trialのseed、seat、Policy / agent組合せ、evaluation scope、試行数等を計画し、raw resultを収集・集計して比較します。execution / observationを利用できますが、integration layerへcomparison semanticsを逆流させません。

## Issue placement rules

新しい機能や設計課題は、主たる意味契約のownerへ置きます。

- 麻雀rules / state transition / scoringなら `lisjong-engine`
- 今後のAI開発（共通計算、牌譜の復元、正解作成、学習・予測、新しい対局比較）なら `lisjong`
- 進行中のT1なら `lisjong-learning` と `lisjong-arena` の既存Issue
- 過去の実験の再現、seedの記録、稼働中のbot、外部対局への接続なら `lisjong-arena`
- 半荘の教育的評価・出題・学習履歴なら `lisjong-study`
- Human-facing presentation / input / Human Play / spectator / replay consumerなら `lisjong-play`
- repository boundary / dependency / ownership ruleの変更なら `lisjong-project`

既存Arena Learning implementationの保守・historical compatibilityはArena Issueで扱えますが、それを理由に新しいcanonical Learning capabilityをArenaへ追加しません。

複数repositoryに変更が必要でも、同じsemantic contractを重複所有しません。cross-repository artifactはowner / version / provenanceを明示し、artifact経由のhidden reverse dependencyを作りません。

## Seed allocation / provenance

今後の `lisjong` のseedは `lisjong` の1ファイルで管理します（[ADR 0015](decisions/0015-lighten-development-rules.md)）。以下はArenaの既存の記録に適用します。

scientific / qualification / evaluation / training populationのseed allocationは、ecosystem-wide single registryではなく **owner-scoped authoritative ledger** で管理します。

Arena実行分はArena、各AI自身が生成するpopulationは具体的なproducer成立時に当該ownerが管理します。

seed integer単体をglobal identityとせず、generator / environment / producer / derivation semanticsを含むversioned `seed_domain` をcollision scopeとします。同一domain内ではowner ledgerがreuseをfail closedし、cross-owner / cross-domain non-overlapはscientific protocolが要求する場合だけexplicit provenance contractで検証します。

project-wide interoperabilityでは、少なくとも `allocation_identity`、`seed_domain`、authorizing ledger revision、`seed_membership_identity` を照合可能にします。`RESERVED / COMMITTED / RETIRED` のstate semantics、freshness、authority publication、concurrency、historical bootstrapを含む詳細は [Seed allocation / provenance contract](seed-allocation-provenance.md) を正本とします。判断の背景は [ADR 0009: Owner-scoped seed allocation and provenance](decisions/0009-owner-scoped-seed-allocation-provenance.md) を参照してください。

## Source-of-truth boundary

```text
lisjong-project
    ecosystemの構造
    cross-repository principles
    repository ownership / dependency direction
    adoption and evidence boundaries

各repositoryのarchitecture
    repository内部の構造
    concrete contract / implementation boundary

GitHub Issues / PRs
    現在の仕事
    concrete adoption / protocol decisions
    experiment result / progress
```

この境界を維持し、現在のIssue番号や完了状況、特定OSSのversion、具体的evaluation / training protocol等をproject-wide architectureへ埋め込まないことを基本ルールとします。
