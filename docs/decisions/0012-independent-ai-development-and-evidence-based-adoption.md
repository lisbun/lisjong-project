# ADR 0012 — Independent AI Development and Evidence-Based Adoption

## Status

Accepted（2026-12-12 JST）。[全体戦略 #84](https://github.com/lisbun/lisjong-project/issues/84)・[Learning #74](https://github.com/lisbun/lisjong-project/issues/74)・[分担 #75](https://github.com/lisbun/lisjong-project/issues/75)のユーザー決定を記録する。[#142](https://github.com/lisbun/lisjong-project/issues/142)の実装・保護整備の完了や個別実行の許可を意味しない。

> 2026-12-23 追記：[投資方針の変更](https://github.com/lisbun/lisjong-project/issues/84#issuecomment-7964772667)により、純粋Heuristicの積極的な単体強化を原則終了し、Learning・Hybridに集中する。所有・依存方向、採用版、証拠の扱いを維持する。以下は採用時の記録。

> 2026-12-30 追記：中心目標、`lisjong-study` の追加、Playの主目的は[ADR 0013](0013-study-centered-goal-and-ownership.md)で更新する。それ以外の内容は維持する。

> 2026-12-31 追記：新規Learningの担当と今後のAI開発の置き場所は[ADR 0014](0014-consolidate-ai-development-in-lisjong.md)で更新する。

## 決定の理由

いずれかのAIでRiichiLab R1800を目指す。局面解析と判断説明にも独立した価値がある。毎回の昇格比較、厳密な分類や一括移管に先立って、実際に使える候補を改善する。重要な判断では、問う効果に対応する独立した証拠を要求する。

## 開発と接続

- lisjongはHeuristic・共通計算・既存契約とL2a等の既存資産、lisjong-learningは新規Learningのデータ解釈から推論・説明までを所有する。engineはルールと観測境界、Arenaは実行・観測・比較、Playは人間の対局と表示、Projectは横断判断を担う。[依存方向](../architecture.md)を維持し、旧資産の移動や汎用基盤を要求しない。
- 通常打牌BCの小さな縦切りが第一候補。Rust-first / Python-allowed。モデル・教師・データ数・接続方式は未決。規則と学習の併用を認め、所属と実際の方式を区別する。親Policy、版・設定・教師・データ・モデルを記録し、固定親からの追加利益を検証する。同じ成果を両AIへ重複計上しない。
- producerのversioned sourceから特徴量を再構築できるよう観測・合法手・選択/適用行動・来歴を分ける。非公開truthは許されたoffline教師等に限定。未知schema、artifact・実環境identityの不一致はfail closed。weightはGit外のimmutable snapshotとし、任意コードを復元しない。公開と非公開の境界を守る。[#86](https://github.com/lisbun/lisjong-project/issues/86)に従い新規取得はHOLD。RiichiLabの条件変更は2026-12-13 09:00 JST以降に終了した対局が予定対象。実際の切替・帰属・取得負荷・来歴・版別再構築と用途別許諾を確認し、旧ログ・bot・weightへ遡及・拡張しない。

## 採用と証拠

| 役割 | 初期状態と変更の扱い |
| --- | --- |
| Stable | [Heuristic #80](https://github.com/lisbun/lisjong-project/issues/80#issuecomment-5834294959) の placement-aware-speed-call と [Learning #127](https://github.com/lisbun/lisjong-project/issues/127#issuecomment-6743073814) のexact L2a M1+R1。revision・設定・checkpoint・digest等をそのまま継承。変更はユーザー判断 |
| Development | [Heuristic RR #387](https://github.com/lisbun/lisjong/issues/387)、Learningは未指定。AIが指定・更新・切り戻しを行い、根拠・理由・exact identity・未確認事項を既存Issue / PRと各ownerのPolicy状態に記録。都度の正式評価・承認不要。優越や非劣性を示さない |
| 固定baseline | 長期の節目に直接比較。歴史的C0と初期Hの評価版は同じ2a9debeでも役割を区別する。世代間の差を足さない |
| 稼働版 | 実際に配備する版を個別承認し[registry](../riichilab-strength-registry.md)に境界を記録。運用ratingとcontrolled evidenceを合成しない |

Projectが全体の採用方針と重要判断を持ち、詳細は該当AI ownerへ置く。旧L2aの記録はlisjongに残す。[#69](https://github.com/lisbun/lisjong-project/issues/69)によりOverall・DIRECT / INHERITEDを廃止。過去の直接比較と共通コードは保存する。

1. 正しさ・挙動不変の保守は仕様・差分・回帰で確認。候補は安価な開発比較で選ぶ。統合前は別開発seed・別相手で必要な再確認を行う。
2. 棋力によるStable変更・重要な主張・必要な投入判断には適合する独立正式半荘を用いる。候補全体の効果を個別変更に帰属させない。比較相手の同名mainを採用版と仮定せず、差分・固定入力等で同一性を示せなければ比較対象と主張を限定する。
3. [#83](https://github.com/lisbun/lisjong-project/issues/83)に従い、対C0・AI間比較を恒例化しない。既存のfamily・allowlist・artifact制限は維持。Heuristic v1は同一revision・学習artifactなし、既存LearningはL2a対Arm Yの固定binding。Hybridや新AIの受理は別判断。
4. 候補・相手・主指標・K・検出力・判定・停止・環境・予算を事前固定し、反復検定の多重性も考慮。TRAIN・選択・再確認・独立評価を同一対局/seedの派生物ごと分離する。正式用に使用済み・RETIREDを流用しない。監視・局単位記録・独立verifyと独立レビューを維持し、結果後の追加seed・条件変更で救済しない。未実行、不通過、判定不能、技術STOP / INVALIDを分ける。

## 運用と旧判断

[#87](https://github.com/lisbun/lisjong-project/issues/87)の全面移行計画は終了。[#97](https://github.com/lisbun/lisjong-project/issues/97)へ集約した自律loopを再開しない。実験・学習・実戦・取得・課金・採用・設定は[承認境界](../../AGENTS.md)に従う。[#142](https://github.com/lisbun/lisjong-project/issues/142)でPlay・Learningそれぞれの保護成立を確認し、通常開発の#106を両repoにも適用した。以下の置換は旧結果、seed、失敗、identity、凍結済み契約を遡及変更しない。

| ADR | 現行の適用範囲 |
| --- | --- |
| [0001](0001-repository-boundaries.md) | 部分置換。基本分離を維持し、外部実行は0002、AI配置は0012に従う。 |
| [0002](0002-external-execution-observation-ownership.md) | 維持。外部接続・観測はArena。AI側の記述は対象AI ownerに読み替える。 |
| [0003](0003-external-research-source-use-boundary.md) | 利用の5境界と不明時HOLDを維持。旧Learning配置は復活しない。 |
| [0004](0004-champion-family-separation.md) | 制度を置換。Champion・必須family分類・Leader運用を終了。独立した改善追跡・来歴と過適合防止は維持。 |
| [0005](0005-overall-champion-aabb-half.md) | 歴史的判断。Overall指定、継承・再確立義務は廃止。AABBの対称席・独立性・判定記録と固定契約は保存。 |
| [0006](0006-riichilab-external-strength-registry.md) | 部分置換。Championの役割のみ終了。exact deployment・200戦・品質・carry-overを維持。 |
| [0007](0007-cross-repo-development-environment-identity.md) | 維持。既存Python VCS pin・PEP 610照合は継続。新規接続への適用は方式決定時に判断。 |
| [0008](0008-learning-and-learned-policy-ownership.md) | 単一AI ownerを置換。source再構築、学習・推論の意味、artifact、hostingと依存の分離・段階的再利用を継承。 |
| [0009](0009-owner-scoped-seed-allocation-provenance.md) | 維持。実行populationごとのownerとledger、明示的な独立性・来歴照合を継承。 |
| [0010](0010-rust-production-python-research.md) | 部分置換。production全体のPython非依存化計画は終了。既存native必須、意味保存・配布・回帰検証を維持。 |
| [0011](0011-autonomous-strength-loop.md) | 歴史的判断。旧昇格・分類を失効、無人運用・自動merge権限は凍結。未決項目の回答・準備は現行作業でない。 |
