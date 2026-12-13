# 現在の作業索引

2026-12-13 JST。進捗は対象Issue / PRの現行判断を確認する。

## Now

- [全体 #84](https://github.com/lisbun/lisjong-project/issues/84)・[Learning #74](https://github.com/lisbun/lisjong-project/issues/74)・[分担 #75](https://github.com/lisbun/lisjong-project/issues/75)。いずれかのAIでRiichiLab R1800を目指す。棚卸と旧loopの集約は終了。無人運用は凍結。
- 初期Stableは placement-aware-speed-call と exact L2a M1+R1。Heuristic DevelopmentはRR、Learningは未指定。Overallは廃止。詳細は[既存Policy状態](https://github.com/lisbun/lisjong/blob/main/docs/policy-status.md)と各ownerの記録。稼働版は別管理。
- [横断整合 #142](https://github.com/lisbun/lisjong-project/issues/142)で6 repoの文書整合を反映済み。[Play](https://github.com/lisbun/lisjong-play/blob/main/AGENTS.md)と[Learning](https://github.com/lisbun/lisjong-learning/blob/main/AGENTS.md)の保護整備を終え、[通常開発の継続承認 #106](https://github.com/lisbun/lisjong-project/issues/106)は全6 repoに適用済み。Learningはソースと文書を公開。牌譜・学習データ・学習済みモデルの公開とライセンス付与・変更は別判断。
- [Learning MVP #1](https://github.com/lisbun/lisjong-learning/issues/1)で通常打牌BCの[初回学習](https://github.com/lisbun/lisjong-learning/issues/1#issuecomment-7663333518)（固定10対局）と[D18結果](https://github.com/lisbun/lisjong-learning/issues/1#issuecomment-7664092295)（18半荘、[訂正](https://github.com/lisbun/lisjong-learning/issues/1#issuecomment-7664125490)適用）のverify成功。D18はDEVELOPMENTの記述結果。正式評価やR1800達成の根拠には使わない。

## Next

- [Learning #74](https://github.com/lisbun/lisjong-project/issues/74)では、通常打牌の改善案を既存の計算資産・適用範囲・検証費用から選ぶ。追加取得・学習・対局は別途承認。
- [lisjong #387](https://github.com/lisbun/lisjong/issues/387)の発動頻度測定・SELECT・CONFIRMと、[同 #285](https://github.com/lisbun/lisjong/issues/285)の独立formal testは実装済み・未実行。凍結条件を維持し、実行と資源配分は個別判断。RR単独の正式評価を既定にしない。
- [Arena #571](https://github.com/lisbun/lisjong-arena/issues/571)の12h最終請求照合・終了判断が残る。月初に実戦・検証結果・AWS利用額・次の判断を#84で確認する。配分は固定しない。
- [依存条件](BLOCKING.md)・[人の作業](HUMAN.md)は対象作業だけに適用する。
