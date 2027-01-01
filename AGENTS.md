# lisjong-project

横断設計、方針、現在地の文書を置く。実装は各リポジトリに置く。

**作業の前に[開発の共通ルール](docs/development-rules.md)を読む。** 要点: 予測に相手の手牌や未来を入れない。課金・ランク戦・公開・新しい牌譜の取得は事前承認。秘密情報・牌譜・モデルをcommitしない。mainへ直接pushしない。

- 現在地は[STATE](STATE.md)、依存条件は[BLOCKING](BLOCKING.md)、ユーザーの作業は[HUMAN](HUMAN.md)。作業に関係するIssue / PRだけを読む。
- 正本: 全体の目標は#84、学習の方針は#74、リポジトリの集約は#175と[ADR 0014](docs/decisions/0014-consolidate-ai-development-in-lisjong.md)、設計は[Architecture](docs/architecture.md)。
- STATEは50行以内の索引にする。解消した項目は消し、完了の履歴やログをためない。
- 長く残す横断的な決定だけをADRにする。目標・分担・共通ルールの変更はユーザーが決める。
- 文書の変更は `git diff --check` と相対リンクを確認する。このリポジトリに自動テストはない。
