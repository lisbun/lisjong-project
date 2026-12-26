# 現在の作業索引

2026-12-26 JST。進捗は対象Issue / PRの現行判断を確認する。

## Now

- 正本は、全体の目標・評価・予算が[#84](https://github.com/lisbun/lisjong-project/issues/84)、次世代技術の投資順序が[#155](https://github.com/lisbun/lisjong-project/issues/155)、Learningの方針が[#74](https://github.com/lisbun/lisjong-project/issues/74)、分担が[#75](https://github.com/lisbun/lisjong-project/issues/75)。
- 対外指標はRiichiLabのDaily Rating。現行2 Botの公式値は未取得のまま、計測（[Arena #641](https://github.com/lisbun/lisjong-arena/issues/641)）は[終了した](https://github.com/lisbun/lisjong-arena/issues/641#issuecomment-8037415915)。次の数値目標は[#151](https://github.com/lisbun/lisjong-project/issues/151)で決める。旧OpenSkill R1800は履歴。
- 初期Stableは placement-aware-speed-call と exact L2a M1+R1。Heuristic DevelopmentはRR、Learningは未指定。詳細は[Policy状態](https://github.com/lisbun/lisjong/blob/main/docs/policy-status.md)。稼働版は別管理。
- HandBeliefのHB0は終了。[HB0.2段階BはINVALID](https://github.com/lisbun/lisjong-arena/issues/647#issuecomment-7994535619)、[HB0.3は未実行](https://github.com/lisbun/lisjong-arena/issues/657#issuecomment-7994537251)。[HB-R0作業票v2](https://github.com/lisbun/lisjong-project/issues/152#issuecomment-7995260685)は確定済み。牌譜取得・実装・実行は未承認。
- 一人麻雀のS3（[Learning #29](https://github.com/lisbun/lisjong-learning/issues/29)）は完了。M2は研究候補で、HS超えは未確認。
- #155のT0（既存経路の費用と教師の棚卸）は[計測完了](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-7963387037)。牌譜の復元の高速化は見送り（暫定）。教師4体・140卓で件数の一次選別を通ったのは、打牌・チー・ポン。精度や棋力の確認ではない。
- [手が食い違う局面の分岐評価](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-8080848240)は次回の計画改訂に向けた検討案。現行T1の手順と判定は維持する。[終了UTC 2026-12-13〜12-22の四麻全卓と派生物](https://github.com/lisbun/lisjong-project/issues/74#issuecomment-8080893164)は独立評価から除外する。

## Next

1. [#155のT1（learning-bot）を優先](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-7995268926)し、[段階Aの実行票案v4](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-8011749675)を独立レビューする。開始時期は未定。レビュー後に[Arena #654の固定版](https://github.com/lisbun/lisjong-arena/issues/654#issuecomment-7998622367)でPCの偽bot隔離試験（`check`、失敗・skip 0件）を確認し、承認②を判断する。第三者の重みと実行物の取得・実行、seed予約、対局、依存追加、学習は未承認。
2. 次の数値目標を、[非公式の推定](https://github.com/lisbun/lisjong-project/issues/151#issuecomment-8037417053)を目安に決めるか、公式値を取り直してから決めるかを、ユーザーが#151で判断する。順位表の掲載条件が2,000半荘に変わり、追加対局なしでは公式値を取れない。
3. T1の本比較の結果が出た時か、T1が途中で止まった時に、ユーザーがHB-R0への着手を再判断する。

純粋Heuristicの追加強化は原則終了。Learning・Hybridに集中する。[lisjong #285](https://github.com/lisbun/lisjong/issues/285)はHandBeliefと独立に保留。門前非リーチは[#152](https://github.com/lisbun/lisjong-project/issues/152)に集約し保留。正式半荘の予定はない（[開始条件](docs/engine-evaluation-transition.md)）。

月初に、実戦と検証の結果、AWS利用額、次の判断を#84で確認する。[依存条件](BLOCKING.md)と[人の作業](HUMAN.md)は、対象の作業だけに適用する。
