# 現在の作業索引

2026-12-23 JST。進捗は対象Issue / PRの現行判断を確認する。

## Now

- 正本は、全体の目標・評価・予算が[#84](https://github.com/lisbun/lisjong-project/issues/84)、次世代技術の投資順序が[#155](https://github.com/lisbun/lisjong-project/issues/155)、Learningの方針が[#74](https://github.com/lisbun/lisjong-project/issues/74)、分担が[#75](https://github.com/lisbun/lisjong-project/issues/75)。
- 対外指標はRiichiLabのDaily Rating。基準値は[Arena #641](https://github.com/lisbun/lisjong-arena/issues/641)で計測中、次の数値目標は[#151](https://github.com/lisbun/lisjong-project/issues/151)で決める。旧OpenSkill R1800は履歴。
- 初期Stableは placement-aware-speed-call と exact L2a M1+R1。Heuristic DevelopmentはRR、Learningは未指定。詳細は[Policy状態](https://github.com/lisbun/lisjong/blob/main/docs/policy-status.md)。稼働版は別管理。
- HandBeliefのHB0は終了。[HB0.2段階BはINVALID](https://github.com/lisbun/lisjong-arena/issues/647#issuecomment-7994535619)、[HB0.3は未実行](https://github.com/lisbun/lisjong-arena/issues/657#issuecomment-7994537251)。HB-R0の牌譜取得・実装・実行は未承認。
- 一人麻雀のS3（[Learning #29](https://github.com/lisbun/lisjong-learning/issues/29)）は完了。M2は研究候補で、HS超えは未確認。
- #155のT0（既存経路の費用と教師の棚卸）は[計測完了](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-7963387037)。牌譜の復元の高速化は見送り（暫定）。教師4体・140卓で件数の一次選別を通ったのは、打牌・チー・ポン。精度や棋力の確認ではない。

## Next

1. [#152](https://github.com/lisbun/lisjong-project/issues/152) のHB-R0作業票で、新規牌譜の取得経路と教師データの仕様を確定する。
2. Arena #641の基準値を、2027-01-12 09:05 JSTの日次更新で取得する。その後、#151で目標を決める。
3. #155のT1（公開強豪botに直接教わる学習と、現行Stableとの比較）。計画は[v3](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-7965132332)と[v3.1](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-7965360141)で、[採用と承認①の範囲](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-7965618900)を記録済み。[Arena #654](https://github.com/lisbun/lisjong-arena/issues/654)で、教師候補 Miai B との対局の接続・隔離・記録（[PR #655](https://github.com/lisbun/lisjong-arena/pull/655)）、続けて計画・予算・判定を、合成データと偽botだけで実装する。その後、利用条件の全文確認と承認②へ進む。第三者の重みと実行物の取得・実行、seed予約、対局、依存追加、学習は未承認。

純粋Heuristicの追加強化は原則終了。Learning・Hybridに集中する。[lisjong #285](https://github.com/lisbun/lisjong/issues/285)はHandBeliefと独立に保留。門前非リーチは[#152](https://github.com/lisbun/lisjong-project/issues/152)に集約し保留。正式半荘の予定はない（[開始条件](docs/engine-evaluation-transition.md)）。

月初に、実戦と検証の結果、AWS利用額、次の判断を#84で確認する。[依存条件](BLOCKING.md)と[人の作業](HUMAN.md)は、対象の作業だけに適用する。
