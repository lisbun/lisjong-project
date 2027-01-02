# ADR 0013 — Study-Centered Goal and Repository Ownership

## Status

中心目標は2026-12-30 JSTに[ユーザーが決定](https://github.com/lisbun/lisjong-project/issues/84#issuecomment-8192270488)。以下の責務分担と依存方向は、本ADRを含む[PR #170](https://github.com/lisbun/lisjong-project/pull/170)のmergeをもって採用する。

**改称（2027-01-02、ユーザー決定）：** 「打牌研究室（仮称）」は、リポジトリと同じ `lisjong-study` と呼ぶ。本文は決定時のまま残す。目標と分担は変わらない。

## 決定

1. 打牌研究室（仮称）を、lisjongプロジェクトの中心目標とする。自分の牌譜から学び、次の対局で判断を改善できる環境を、個人利用から一般公開へ育てる。
2. `lisjong-study` を7つ目のrepositoryとして責務分担に加える。判断の抽出、教材の採否、出題・解説、復習と成長の記録を所有する。
3. `lisjong-play` の主目的を、牌譜再生と局面・解析の可視化とする。既存の人間対局と観戦は維持する。
4. Studyは提供側を一方向に利用する。engine、lisjong、lisjong-learning、Arena、PlayはStudyや個人の履歴に依存しない。

詳細は[Architecture](../architecture.md)、段階と公開判定は[打牌研究室のロードマップ](../study-roadmap.md)を正本とする。

## 理由

[ADR 0012](0012-independent-ai-development-and-evidence-based-adoption.md)は、局面解析と判断説明に棋力とは独立した価値を認めている。[#155](https://github.com/lisbun/lisjong-project/issues/155)も、人が牌譜を見直して判断を改善することを目標に挙げる。教材の採否や個人の学習履歴は、ルール、AIの意味契約、実行・評価、描画のどの既存ownerにも属さないため、独立した所有先を置く。

## 変えないこと

- 対局AIの棋力強化は継続する。Daily Ratingを含む指標、評価原則、着手順、保留、予算、承認条件は[#84](https://github.com/lisbun/lisjong-project/issues/84)と各計画に従う。棋力と人の学習への効果は別々に評価する。
- Stable / Development / 稼働版、既存の証拠、seed、artifactの扱いは変えない。
- 復元処理の移管、新しい共通リポジトリ、サーバー導入、データ取得、実験、課金、外部公開は、本ADRでは承認しない。

## 旧判断との関係

ADR 0012のうち、「Playは人間の対局と表示」とするPlayの主目的と、[#75](https://github.com/lisbun/lisjong-project/issues/75)の6 repositoryの分担を、上記の範囲で更新する。それ以外は維持する。
