# 現在の作業索引

2027-01-02。進捗は対象Issue / PRの現行判断を確認する。

## Now

- 棋力の目標は、権利関係を確認できた強豪麻雀AIを参考に、lisjongを強豪AIに匹敵する麻雀AIに育てること（2027-01-01 ユーザー決定）。
- 正本は、全体の目標・評価・予算が[#84](https://github.com/lisbun/lisjong-project/issues/84)、次世代技術の投資順序が[#155](https://github.com/lisbun/lisjong-project/issues/155)、Learningの方針が[#74](https://github.com/lisbun/lisjong-project/issues/74)、分担と集約の移行が[#175](https://github.com/lisbun/lisjong-project/issues/175)（[ADR 0014](docs/decisions/0014-consolidate-ai-development-in-lisjong.md)）。
- 対外指標はRiichiLabのDaily Rating。現行2 Botの公式値は未取得のまま、計測（[Arena #641](https://github.com/lisbun/lisjong-arena/issues/641)）は[終了した](https://github.com/lisbun/lisjong-arena/issues/641#issuecomment-8037415915)。次の数値目標は[#151](https://github.com/lisbun/lisjong-project/issues/151)で決める。旧OpenSkill R1800は履歴。
- 初期Stableは placement-aware-speed-call と exact L2a M1+R1。Heuristic DevelopmentはRR、Learningは未指定。詳細は[Policy状態](https://github.com/lisbun/lisjong/blob/main/docs/policy-status.md)。稼働版は別管理。
- HandBeliefのHB0は終了。[HB0.2段階BはINVALID](https://github.com/lisbun/lisjong-arena/issues/647#issuecomment-7994535619)、[HB0.3は未実行](https://github.com/lisbun/lisjong-arena/issues/657#issuecomment-7994537251)。[HB-R0作業票v2](https://github.com/lisbun/lisjong-project/issues/152#issuecomment-7995260685)は確定済み。牌譜取得・実装・実行は未承認。先行する待ち読みだけは下のNext 3で扱う。
- 一人麻雀のS3（[Learning #29](https://github.com/lisbun/lisjong-learning/issues/29)）は完了。M2は研究候補で、HS超えは未確認。
- #155のT0（既存経路の費用と教師の棚卸）は[計測完了](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-7963387037)。牌譜の復元の高速化は見送り（暫定）。教師4体・140卓で件数の一次選別を通ったのは、打牌・チー・ポン。精度や棋力の確認ではない。
- [手が食い違う局面の分岐評価](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-8080848240)は次回の計画改訂に向けた検討案。[終了UTC 2026-12-13〜12-22の四麻全卓と派生物](https://github.com/lisbun/lisjong-project/issues/74#issuecomment-8080893164)は独立評価から除外する。

## Next

1. T1のモデルM1は、対Stableで[GO](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-8268815164)だったが、Epsilon-Prism v4.0 Attackには[大きく負け越した](https://github.com/lisbun/lisjong-project/issues/184#issuecomment-8288278349)（段階A専用ルール、1席あたり−23.2 pt）。M1の解析・強化・採用とRiichiLabへの参加は[保留](https://github.com/lisbun/lisjong-project/issues/181#issuecomment-8292970973)（2027-01-02 ユーザー決定）。次は、Miai本体を土台に放銃率で判断を補正すると強くなるかの検証を、[#155](https://github.com/lisbun/lisjong-project/issues/155)の「次の順序」に従って計画する（実行は未承認）。
2. 次の数値目標を、[非公式の推定](https://github.com/lisbun/lisjong-project/issues/151#issuecomment-8037417053)を目安に決めるか、公式値を取り直してから決めるかを、ユーザーが#151で判断する。順位表の掲載条件が2,000半荘に変わり、追加対局なしでは公式値を取れない。
3. 待ち読みは[lisjong #421](https://github.com/lisbun/lisjong/issues/421)で進める。放銃率は[15区分中14区分が合格](https://github.com/lisbun/lisjong/issues/421#issuecomment-8289801446)し、打牌研究室の表示へ接続中（[lisjong #436](https://github.com/lisbun/lisjong/pull/436)）。棋力への効果は未測定。手牌推定など、待ち読み以外のHB-R0は、T1の結果が出たので、ユーザーが着手を再判断する。山読みは[#174](https://github.com/lisbun/lisjong-project/issues/174)で保留を解除した。
4. AI開発の`lisjong`への集約を、[#175](https://github.com/lisbun/lisjong-project/issues/175)の「引き継ぎ」に従って進める。終了した実験のコードとテストは[削除済み](https://github.com/lisbun/lisjong/pull/428)。`lisjong-learning` の使う部分を移す時期は、[#181](https://github.com/lisbun/lisjong-project/issues/181)の保留により未定。

純粋Heuristicの追加強化は原則終了。Learning・Hybridに集中する。[lisjong #285](https://github.com/lisbun/lisjong/issues/285)は正式試験をせずに終了（精度は未判定）。門前非リーチの待ち読みは、[#152の決定](https://github.com/lisbun/lisjong-project/issues/152#issuecomment-8266768984)により対象に含める。正式半荘の予定はない（[開始条件](docs/engine-evaluation-transition.md)）。

月初に、実戦と検証の結果、AWS利用額、次の判断を#84で確認する。[依存条件](BLOCKING.md)と[人の作業](HUMAN.md)は、対象の作業だけに適用する。
