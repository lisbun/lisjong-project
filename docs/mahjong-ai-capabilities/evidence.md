# lisjong の現有能力と証拠

[全体](README.md) ／ [能力一覧](catalog.md) ／ [次の投資](roadmap.md)

2026-12-14 JSTの調査断面。ソース・契約の静的確認と、Issueに報告された過去の実測を区別する。今回は牌譜や評価成果物を開かず、実測を再現していない。実施状況は各Issueの決定・訂正を優先し、実装時点のREADMEの「未実行」だけでは判定しない。

## 6 repo の境界と調査版

リンクは原則として確認した版に固定した。版は調査対象であり、採用版・実験版・稼働版の同一性を示すものではない。

| owner・照合版 | 確認した責務・資産 | この分類での使い方 |
| --- | --- | --- |
| [Project ff1fb0a](https://github.com/lisbun/lisjong-project/blob/ff1fb0a24eb81f503b2134163d01f6041453cc37/docs/architecture.md) | [長期能力](https://github.com/lisbun/lisjong-project/blob/ff1fb0a24eb81f503b2134163d01f6041453cc37/docs/roadmap.md)、[統計原則](https://github.com/lisbun/lisjong-project/blob/ff1fb0a24eb81f503b2134163d01f6041453cc37/docs/mahjong-evaluation-statistics.md)、[ADR 0012](https://github.com/lisbun/lisjong-project/blob/ff1fb0a24eb81f503b2134163d01f6041453cc37/docs/decisions/0012-independent-ai-development-and-evidence-based-adoption.md) | 共通語彙・採否と横断判断。実行依存を作らない |
| [lisjong 35d5198](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/docs/policy-status.md) | [DecisionContext](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/policy_contract/decision_context.py)、[計算](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/hand_evaluation/__init__.py)、Heuristic、既存Learning | AI側の意味・判断・解析。既存の待ち推定等を新規Learningに移管しない |
| [Learning 09e81e5](https://github.com/lisbun/lisjong-learning/blob/09e81e53dbb54f2a31be7fa517c76dce236ed043/README.md) | Rust中心の新規Learning、教師行、[適用判定](https://github.com/lisbun/lisjong-learning/blob/09e81e53dbb54f2a31be7fa517c76dce236ed043/adapters/monzen_gate.py)、推論、[一人麻雀の方策](https://github.com/lisbun/lisjong-learning/blob/09e81e53dbb54f2a31be7fa517c76dce236ed043/adapters/one_player_policies.py) | 模倣・説明・方策の効果を分ける。既存の親から継いだ能力を重複計上しない |
| [Arena 2edb015](https://github.com/lisbun/lisjong-arena/blob/2edb0157fb76cb852e28559451d9d9cbdc465fff/docs/architecture.md) | [GameTrace](https://github.com/lisbun/lisjong-arena/blob/2edb0157fb76cb852e28559451d9d9cbdc465fff/src/lisjong_arena/game_trace.py)、[鳴きの対応](https://github.com/lisbun/lisjong-arena/blob/2edb0157fb76cb852e28559451d9d9cbdc465fff/docs/call-value-shadow-534.md)、[比較仕様](https://github.com/lisbun/lisjong-arena/blob/2edb0157fb76cb852e28559451d9d9cbdc465fff/docs/heuristic-candidate-engine-aabb-half.md) | 実行・観測・再構築・来歴・検証と比較。推定値や選択理由の意味はAI側が持つ |
| [engine 7eee802](https://github.com/lisbun/lisjong-engine/blob/7eee8024cc869b637718d31ab970ae8e8b8fd0bf/docs/architecture.md) | [自席観測](https://github.com/lisbun/lisjong-engine/blob/7eee8024cc869b637718d31ab970ae8e8b8fd0bf/src/lisjong_engine/observation.py)、[RuleSet](https://github.com/lisbun/lisjong-engine/blob/7eee8024cc869b637718d31ab970ae8e8b8fd0bf/src/lisjong_engine/rules.py)、合法手・競合・採点・終局 | 自前対局のルールの基準。戦術を入れず、外部サーバーとの一致も仮定しない |
| [Play 51879ad](https://github.com/lisbun/lisjong-play/blob/51879adab93ba7f5ca0f1e6a35ff724073d5c23a/docs/architecture.md) | 人の操作、[自席盤面への投影](https://github.com/lisbun/lisjong-play/blob/51879adab93ba7f5ca0f1e6a35ff724073d5c23a/src/lisjong_play/policy_input_board.py)、replay・観戦 | 説明の表示候補。人の入力とAI契約を分離し、表示側で戦術や意図を再計算しない |

## 何を「ある」と数えたか

**実装**は到達可能な計算・規則の確認、**限定**は条件付き・代理量・委譲、**候補**は実験用の実装、**観測**は記録上の差、**未確認**はその問いを裏付ける証拠を今回確認できないこと。明示的な対象外は対象の経路に限る。学習モデルが暗黙に使っている可能性も、実装が別の経路にある可能性も残る。個別優越の証拠は別に要求する。

- **Heuristic** は [PlacementAwareSpeedCallPolicy](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/policies/placement_aware_speed_call.py) 系。Stableの採用根拠は `2a9debe`。Developmentの [RR](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/policies/riichi_response_placement_aware_speed_call.py) は押しドラ1・山24・降りドラ1。[#591](https://github.com/lisbun/lisjong-arena/issues/591#issuecomment-6898904723)のRRは `e7156ee`。#399のbaseline／RRは当該稼働記録の集団名。
- **既存Learning Stable** は [L2a](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/learning/l2a_policy.py) の固定M1＋R1。打牌・反応の採点と強制手・和了・立直等の規則を合成。以下の「新規Learning」は別系列で、Development未指定。BCは教師の行動を模倣する学習。L2aのR1と後述の立直価値実験R1、旧固定baseline C0と門前BCのC0、S2のM1とL2aのM1を区別する。
- **G** は[門前G-v1](https://github.com/lisbun/lisjong-learning/blob/09e81e53dbb54f2a31be7fa517c76dce236ed043/docs/monzen-gate.md)。全席の立直宣言・副露・槓なし、自分の1〜9打目、通常自摸、複数の打牌だけが合法、自摸前は構造非聴牌、どの打牌でも構造聴牌しない。毎判断再判定。ダマの危険は残る。G外は比較ごとの固定方策へ渡す。D18の通常打牌v1とは適用範囲が違う。
- **略記**　門前の比較でC0は局所特徴版、C2は意味特徴版、C3はC2に断么九距離を加えた版。Eは向聴・可視受入・行動番号で選ぶ対照、Xは一人麻雀でG外を受け持つ[共通方策](https://github.com/lisbun/lisjong-learning/blob/09e81e53dbb54f2a31be7fa517c76dce236ed043/docs/one-player.md)。

## ID別の対応

表の「未確認」はとくに断りがなければ、当該能力の選択改善・半荘寄与を含む。各行のIDの定義と測定案は[一覧](catalog.md)と対応する。

| ID | Heuristic・既存資産・共通の基準 | 新規Learningと残る問い |
| --- | --- | --- |
| F01 | engineの自席観測とAIの入力契約を実装 | 再構築から通常打牌まで実績あり。全外部履歴の復元は未確認 |
| F02 | [牌保存と未見在庫](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/belief/__init__.py)を実装 | 可視受入に利用。実山の残数は入力外 |
| F03 | 宣言と宣言牌、合法手の自席整合、Arenaの競合対応 | Gで判定、他の行動は委譲。第三者の全見送りは未観測 |
| F04 | engineで和了・流局判定、AI側に構造計算。#399で外部との判定差あり | Gは構造聴牌を境界に利用。和了可否を学ぶ対象から除外 |
| F05 | ルール別精算とAI側の仮想完成手採点を区別 | 一人麻雀は限定採点。Gが最終配点を最適化する証拠はない |
| R01 | [二段階受入](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/policies/value_aware_two_step_ukeire.py)等を実装 | C2に手牌全体の特徴。全分解の優劣を学べたか未確認 |
| R02 | 3形の最小向聴を計算。#399で経路競合を観測 | S1で競合を診断。経路選択の正解は未確立 |
| R03 | [有限手数の完成計算](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/policies/finite_horizon_completion.py)は自摸機会を条件とする構造完成 | C0/C2を一人麻雀で測定。聴牌速度と実和了の速さは別 |
| R04 | [限定的な先読み](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/policies/targeted_honor_release_terminal_progression.py)あり | S1で同点内の分岐を観測。初回選択の因果寄与は未確認 |
| R05 | 待ち枚数・形の計算資産。出やすさ込みの選択品質は未確認 | 一人麻雀の出口Xが宣言牌を選ぶ。Gモデル自身の待ち選択は対象外 |
| R06 | 短期の構造完成確率には他家和了等が入らない | 一人麻雀はツモのみ。四人の競合込みの効果は未確認 |
| Y01 | 役牌・断么九・混一色／清一色に限定経路 | [C3](https://github.com/lisbun/lisjong-learning/blob/09e81e53dbb54f2a31be7fa517c76dce236ed043/adapters/tanyao_features.py)に断么九距離の候補。役獲得の証拠は未確認 |
| Y02 | 親が見送る他家立直なし等で経路向聴と価値を使う鳴き | Gは鳴きの判断を含まない。将来の副露と協調できるか未確認 |
| Y03 | 仮定した完成手の採点と副露の代理値は別資産 | S1で役の内訳を観測。高安別の選択能力は未確認 |
| Y04 | [#384](https://github.com/lisbun/lisjong/issues/384)の打点推定版は開発確認で不支持 | C2の終点収入を測定。候補別の点数分布や閾値確率の予測は未確認 |
| Y05 | 国士向聴・役満採点あり。希少役の追求・撤退の質は未確認 | C3の限定通常形距離は対象外。希少役の判断は未測定 |
| B01 | HandBeliefと条件付き一様基準あり。真値生成は別用途 | Gから隠れた山を推定する性能は未確認 |
| B02 | 立直や副露への限定対応。[門前非立直者 #286](https://github.com/lisbun/lisjong/issues/286)は保留 | Gは明示的脅威を除外。ダマ聴牌の較正は未確認 |
| B03 | [#285](https://github.com/lisbun/lisjong/issues/285)は構造待ちの選択済み。独立formalは未実行のまま終了（未判定） | Gに導入していない。既存推定の精度と行動利益も別 |
| B04 | 公開情報による相対危険度あり。条件付き支払分布の較正は未確認 | D18の平均放銃手点は撤回済み。推測で補えない |
| B05 | 鳴きの成立を追跡可能。応答の因果モデルは未確認 | 第三者の模倣確率を相手の条件付き応答確率とは扱えない |
| B06 | 複数立直への共通現物等は限定実装。複数相手の同時分布は未確認 | 一人麻雀からは測れない |
| D01 | [待ち機構の危険度](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/policies/mechanism_riichi_defense_yakuhai_call.py)と確定安全を区別 | [#15](https://github.com/lisbun/lisjong-learning/issues/15#issuecomment-7666000788)の共通現物列はオフライン比較。G内では定数 |
| D02 | 現物への絞り込みあり。将来の安全牌枯渇までの優劣は未確認 | Gでは明示的な撤退判断を評価しない |
| D03 | RRは通常モードの対立直一向聴に限定。結果は下表 | G外は委譲。v2の対局投資は保留 |
| D04 | [回し打ち候補](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/policies/attack_limited_mawashi_placement_aware_speed_call.py)あり。[#249](https://github.com/lisbun/lisjong/issues/249)の2版は組入れ見送り | 新規Learningの復帰価値は未確認 |
| D05 | [#379](https://github.com/lisbun/lisjong/issues/379)の単独副露者向け候補は不支持。広い先切り・絞りは未確認 | 無脅威時の先回り効果は切り分けていない |
| A01 | Stable系の打牌順序、L2aの打牌採点あり | v1は対局、GのC0/C2は模倣と一人麻雀、C3は比較用 |
| A02 | 非役牌の即聴牌に見送り例。L2aには反応採点もある | G外。前段の打牌との連携は将来仮説 |
| A03 | 立直規則と宣言牌の段階あり。[旧R1](https://github.com/lisbun/lisjong-arena/issues/550)はNOT-PREDICTIVE | Xは立直可能なら和了優先後に即立直。Gは立直とダマを比較しない |
| A04 | engineに合法性と遷移あり。槓の戦術的優劣は未確認 | 一人麻雀のXは暗槓を選ばない |
| A05 | 和了優先規則あり。条件付き見逃しの利益は未確認 | G外。ツモ受諾をGが学んだとは言えない |
| A06 | [形式聴牌候補](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/policies/keiten_call_placement_aware_speed_call.py)は#379で判定不能 | Xは九種九牌を選ばない。終盤戦略はG外 |
| V01 | 局単位記録、#399の収支分解あり。予測と区別 | 一人麻雀の和了収入は四人の局収支に置換できない |
| V02 | 南4以降の限定モードと[#387候補](https://github.com/lisbun/lisjong/blob/35d51986f051a2c8481d9bba4ecf94fd9672ac0c/src/lisjong/policies/all_last_placement_riichi_response.py)あり。全支払者の厳密な比較ではない | 点差に応じた選択改善は未確認 |
| V03 | engineの連荘・西入等の遷移あり。継続価値の学習・較正は未確認 | 一人麻雀に次局はない |
| V04 | Arenaで最終ptを評価。Stableの全判断で最終ptを明示推定する証拠はない | v1の半荘記録はある。模倣損失は最終ptを直接測らない |
| V05 | #249に別相手比較。#399は観測母集団が異なる | S2は複数教師でも運営者・版が偏る。汎化は未確認 |
| S01 | 規則の優先順・限定モードで裁定。全候補の共通価値は未確認 | 線形模倣で候補を順位付け。打点・守備の交換比は不明 |
| S02 | 鳴き後の経路保持あり。混一色の序盤からの形成は観測止まり | Gと将来の副露の連携は未測定 |
| S03 | RRで現在条件に応じて再判断。連続した再進出の価値は未確認 | Gの再介入は担当切替。押し返し習得とは別 |
| S04 | [鳴きの診断](https://github.com/lisbun/lisjong-arena/issues/536)は低頻度停止。競合・不成立を区別 | GとXの引渡しを実装。四人での固定親との相互作用は未確認 |
| S05 | 契約不整合時の拒否あり。時間・予測不確実性に応じた適応は未確認 | 適用判定あり。未知モデルを任意に代替しない |
| X01 | 特定判断の解析経路あり。全判断の説明は未確認 | v1で候補別模倣スコアを記録可能。D18集計から復元は不可 |
| X02 | Playの局面表示は実装。反実仮想の説明の正しさは未確認 | 代替候補の模倣差を価値差とは呼べない |
| X03 | 観測・解析の分離契約あり。人の誤解防止効果は未測定 | Gの適用外理由を記録。説明の理解度は未測定 |

## #399をどう読むか

[Heuristic #399](https://github.com/lisbun/lisjong/issues/399)は改善仮説を選ぶための探索。[予備比較](https://github.com/lisbun/lisjong/issues/399#issuecomment-7681703637)の自AIは374ユニーク半荘・453対象席（baseline 213、RR 240、共有79卓）。比較群は176ユニーク半荘・200対象席（4体各50席、共有24卓、2運営者）。両集合で550半荘。強豪8体・各1,000戦を同条件で比較した標本ではない。版・対戦相手・期間は揃わず、4体を独立な4系統とみなせない。以下では「自AI／比較群」の順で示す。

| 観測と出典 | 能力に翻訳すると | 次の判断と反証 |
| --- | --- | --- |
| [非役牌の見送り](https://github.com/lisbun/lisjong/issues/399#issuecomment-7681103399)で、条件に合う反応要求4,595／5,069のうちPass 4,454／4,944、通常ロン有役の即聴牌に進めたもの66件（51席局）／74件（55席局）。**この行だけbaseline／RR順** | A02・Y03・S04。役牌暗刻を残す鳴きと三色・一通等を、鳴いた後の有役待ちという同じ条件で見る[候補A](https://github.com/lisbun/lisjong/issues/399#issuecomment-7683473623) | 実際の変更・成立・得点利益は不明。フリテン、待ち損、門前放棄、強制打牌の危険で消えるなら見送り |
| [向聴非改善の初チー・ポン](https://github.com/lisbun/lisjong/issues/399#issuecomment-7685818420)は成立例8/785 対 203/741。比較群のうち役牌ポン87/203 | R02・R04・Y02。総合向聴の不変でも通常形へ移り受入が変わる | 全合法機会に対する選択率は不明。候補Bの単純規則は両自AIで約0.15件/席半荘、事前目安を下回り単独採用見送りを維持 |
| [副露和了中の混一色](https://github.com/lisbun/lisjong/issues/399#issuecomment-7682182361)は2/336 対 20/209、全席局なら2/4,654 対 20/2,095 | Y01・S02・S04。序盤の他色処理、初副露、経路の継続・撤退が連動 | 初期形を揃え、打牌と鳴きを別々に替えた場合と両方を比較。役の増加だけでは進めない |
| [門前和了中の断么九](https://github.com/lisbun/lisjong-project/issues/74#issuecomment-7683025276)は確認分59/791 対 48/210（自AIの役欠測8、全て該当しても67/791）。一方、[副露和了内](https://github.com/lisbun/lisjong/issues/399#issuecomment-7682182361)では111/336 対 52/209 | Y01・R04。門前／副露で差の方向が逆。全体を「断么九不足」と括れない | 受入が同じときと、犠牲を伴うときを分ける。専用列なしでも経路を維持し得る |
| [七対子の再検証](https://github.com/lisbun/lisjong/issues/399#issuecomment-7689400280)で自AIの厳密競合94件。1〜12巡・七対子2向聴以上・単独最短に絞ると29/33,949。最終同点内で通常形を残せたのは6件 | R02・R04・A01。初期経路差、3自摸完成、受入、同点順を区別 | この定義で七対子優先全般を弱点と断定できない。6件の便益も未測定。現行維持の推奨を支持 |

**照合上の注意**　#399の有役判定は未見待ちと自捨て牌フリテン等を使う近似で、一時フリテンや実際の和了を保証しない。比較群の全反応要求や見送りは分からない。自分の副露に同種牌がある単騎でserverとengineの流局判定が割れた例もある。外部実績の精算と自前の構造定義を列で分ける。集計の出所は [RiichiLab](https://riichi.dev/) の終了済み対局（[取得記録](https://github.com/lisbun/lisjong/issues/399#issuecomment-7681268111)、[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)）。既報の集計を抜粋し、比較順と欠測時の上限を整理した。原牌譜は含まない。

## 棋力と取り違えやすい既存結果

| 比較と証拠 | 報告された結果 | 許される読み方 |
| --- | --- | --- |
| [Arena #375](https://github.com/lisbun/lisjong-arena/issues/375#issuecomment-5833480379)・旧正式半荘 | 当時の親比 +5.6125 pt、95%区間 [+2.11, +9.12]、400半荘 | 限定鳴き・打牌・終盤モードを含む候補全体の支持。三つの個別効果は分からない |
| [#582](https://github.com/lisbun/lisjong-arena/issues/582)・[#583正式結果](https://github.com/lisbun/lisjong-arena/issues/588#issuecomment-6886499017) | L2aはArm Yに優越。別の旧比較では平均順位 L−H が +0.4775、95%区間 [+0.368, +0.587] | 相手・評価量が違う。新規Learningとの比較でもpt差でもない。Overall制度は廃止 |
| [lisjong #379](https://github.com/lisbun/lisjong/issues/379) → [Arena #591](https://github.com/lisbun/lisjong-arena/issues/591#issuecomment-6898904723) | RRは東1局の対象5,167件で +210.1点。半荘では500ブロック・3,000半荘、+0.854 pt、95%区間 [−0.645, +2.352] | D03の開発支持と半荘 INCONCLUSIVE-DEVELOPMENT が並存。RR単独の昇格根拠にならない |
| [Learning #1 D18](https://github.com/lisbun/lisjong-learning/issues/1#issuecomment-7664092295)・[訂正](https://github.com/lisbun/lisjong-learning/issues/1#issuecomment-7664125490) | 18半荘・3ブロックで親比 −50.56 pt。4,516/9,030判断がモデル経由、うち2,751が親と不一致 | 通常打牌v1の開発記述。G導入前の結果。最大の敗因や個別打牌の損は特定できない |
| [#19](https://github.com/lisbun/lisjong-learning/issues/19#issuecomment-7669855584) | 同じGの既使用8対局・1,325行。1対局ずつ外した模倣の平均交差エントロピー（CE）がC0 1.4699 → C2 1.2277 | 局所8特徴と意味19特徴の探索比較。独立評価ではない |
| [Arena #637](https://github.com/lisbun/lisjong-arena/issues/637#issuecomment-7681358339)・[レビュー](https://github.com/lisbun/lisjong-arena/issues/637#issuecomment-7681630218) | 一人麻雀5,000開始。C2−Eは和了収入 +161.22点/開始 [27.06, 295.38]、R10 −2.38ポイント [−3.39, −1.37]。C2−C0は +237.30点、+4.30ポイント | C2−C0は semantic_gain。E対比では速度の許容幅3ポイントを保証できず、実行VALID・推奨inconclusive。使用seedは[COMMITTED](https://github.com/lisbun/lisjong-arena/issues/637#issuecomment-7682041694) |
| [Learning #24 S1](https://github.com/lisbun/lisjong-learning/issues/24#issuecomment-7686102095) | 同じ5,000開始を診断。C2対Eの初回牌種分岐4,903件中2,041件で指定した形・価値指標に差がない。Eは行動番号で決める | Eを超えた部分に単純な同点順の影響があり得る。C2−Eの打点差を意味特徴の成果と決めない。独立な再確認には数えない |

## Learningとの接続

[Project #74の先行整理](https://github.com/lisbun/lisjong-project/issues/74#issuecomment-7667218755)の①ルールはF、②形と③速度はR、④出口はR・Y、⑤行動はA、⑥不完全情報と損失はB・D、⑦局と半荘はV、説明はXに対応する。今回Sを独立に置く理由は、どちらの局面でも個別判断が妥当なのに、引渡しで利益を失う仮説を検査するため。

- [分担の決定](https://github.com/lisbun/lisjong/issues/399#issuecomment-7684888830)・[#74の引継ぎ](https://github.com/lisbun/lisjong-project/issues/74#issuecomment-7684893138)に従い、門前手組みの追加比較はLearning側に集約。#399が原本・来歴を持つ分析済み176半荘・200席を使う設計。独立評価には使えない。
- S2は[#25](https://github.com/lisbun/lisjong-learning/issues/25)の[比較仕様](https://github.com/lisbun/lisjong-learning/blob/09e81e53dbb54f2a31be7fa517c76dce236ed043/docs/s2-teacher-volume.md)。旧C2のM0、強豪部分集合M1・M1h（各5通り）、全TRAINのM2、同じ行のC3であるM3、旧行のC3であるM4。13 fitと保存M0を区別。140/36対局のTRAIN/SELECT。量の主比較はM1平均とM2、特徴はM3対M2。M0対M1は教師以外に標本構成も変わる。教師の純効果とは呼べない。
- C3は[lisjong #400](https://github.com/lisbun/lisjong/issues/400)の限定通常形向聴を使う候補間相対距離1列。七対子、残枚数、和了資格を評価しない。S2の選別条件と保護条件を維持する。[確認時点の判断](https://github.com/lisbun/lisjong-learning/issues/25#issuecomment-7695038776)はsolverの限定修正・合成試験・実行票v3準備まで。実データ処理や学習の結果は前提にしない。
- S3は候補段階。H（ValueAwareTwoStepUkeirePolicy）とHS（PlacementAwareSpeedCallPolicyの門前打牌）を別の参照にし、E・C2・S2から適格となった候補を同じG・共通出口Xで比べる案。**G内の選択を替えた効果**に限る。Stable全体、D18の親、実戦の副露との連携は別の問い。
