# 調査ノートと参考文献

[全体](README.md) ／ [内部の実験・実装・Issue](evidence.md) ／ [統合案](roadmap.md)

確認日 2026-12-14 JST。四人リーチ麻雀の判断を分解・再統合する問いに絞った調査。一次資料の本文・抄録・公開実装・開発者報告は証拠の種類が違う。外部モデルの取得、実行、対戦による再現は行っていない。

## 戦術から得る対照

| 資料 | そこで扱われる内容 | v0.1への反映と留保 |
| --- | --- | --- |
| Daina Chiba, [Riichi Book I](https://dainachiba.github.io/RiichiBooks/) の[立直](https://github.com/dainachiba/RiichiBooks/blob/7936bc07da3db2fcf7abe26e3c054c8f646dd3d2/RiichiBook1-ch7-riichi.tex)・[守備](https://github.com/dainachiba/RiichiBooks/blob/7936bc07da3db2fcf7abe26e3c054c8f646dd3d2/RiichiBook1-ch8-defense.tex)・[副露](https://github.com/dainachiba/RiichiBooks/blob/7936bc07da3db2fcf7abe26e3c054c8f646dd3d2/RiichiBook1-ch9-call.tex) | 待ちと打点、リード時のダマ、現物・筋・壁、待ち改善と役確定、役牌暗刻からの仕掛け、槓 | A02・A03・D01。人向けの戦術分類を境界例の出発点にする。格言を正解ラベルや固定閾値にしない |
| とつげき東北・伊藤毅志（2009）[牌譜の解析による麻雀の分析](https://www.jstage.jst.go.jp/article/jjsai/24/3/24_355/_article/-char/ja/) | 牌譜からの読み、立直・副露・ダマ別に分けた収入や放銃の分析 | V01。頻度と事象発生時の点数の両方を示す。旧母集団の係数を現在のbotに移さない |
| 麻雀数理研究会（2025）[順位争いしてる相手からのリーチに対する一向聴押し引き](https://note.com/mahjong_math/n/n1a08349f6c3b) | 順位間の点差が不均一な場で、対立直一向聴の押し引きをトータルポイントで問う設定 | D03・V02。公開範囲の問題設定を参照。リーチ者の順位と上下の点差を独立に替える。特定条件での結論の転用はしない |

## 戦略を分けてから統合する先行例

| 資料 | 研究の要点 | 設計に効く点と限界 |
| --- | --- | --- |
| 田中悠・池田心（2014）[麻雀初級者のための状況に応じた着手モデル選択](https://ipsj.ixsq.nii.ac.jp/record/99289/files/IPSJ-GI14031010.pdf) | 速度・高得点・放銃回避の評価から戦略を推定し決定木で選ぶ。抄録の戦略分類は約31%、統合評価で上級者の手が上位3候補に入る割合は約86% | S01〜S03。戦略の推定ラベルと着手の候補順位は別の課題。戦略数も目的も異なり、31%を人の真意に対する精度とは読めない |
| Naoki Mizukami & Yoshimasa Tsuruoka（2015）[Building a Computer Mahjong Player Based on Monte Carlo Simulation and Opponent Models](https://www.logos.ic.i.u-tokyo.ac.jp/~tsuruoka/papers/cig2015mizukami.pdf) | 相手の聴牌、和了牌、和了点の予測とモンテカルロシミュレーションを組み合わせた | B02〜B04。分解した予測の確認と、その出力を使う打牌の実験を分ける。待ちの周辺確率だけでは複数相手の支払いは決まらない |
| 水上直紀・鶴岡慶雅（2016）[強化学習を用いた効率的な和了を行う麻雀プレイヤ](https://ipsj.ixsq.nii.ac.jp/record/175342/files/IPSJ-GPWS2016013.pdf) | 和了点予測と期待最終順位を使った。高得点で和了する技術を得ても元のプログラムに自己対戦で勝ち越せなかったと報告 | Y04・V04。打点と総合成績の乖離を直接示す事例。打点推定一般の否定まではできない |
| Moyuru Kurita & Kunihito Hoki（2019、プレプリント）[Method for Constructing Artificial Intelligence Player with Abstraction to Markov Decision Processes in Multiplayer Game of Mahjong](https://arxiv.org/abs/1904.07491) 第VI節 | 局を複数のマルコフ決定過程に抽象化。和了・聴牌・降り等の部分問題から元の局面の価値を推定 | R・D・V・S。比較単位を局結果に戻す先例。相手の近似、各確率の結合、状態の省略が誤差源になる |
| 青木幸聖・穴田一（2020）[鳴きを考慮した麻雀AI](https://ipsj.ixsq.nii.ac.jp/record/204345/files/IPSJ-JNL6104028.pdf) | 役構築の可能性を扱うCHEを活かして鳴きに対応し、既存手法と比較 | Y01・A02。役をどの程度作り得るかと、今鳴いて役が成立するかを区別。比較条件が異なるため#399の候補Aを直接支持しない |

## 強豪AI・公開実装から得る設計上の選択肢

| 資料 | 確認した範囲 | 持ち込む問い |
| --- | --- | --- |
| Junjie Li ほか（2020）[Suphx: Mastering Mahjong with Deep Reinforcement Learning](https://arxiv.org/abs/2003.13590)、[本文](https://arxiv.org/pdf/2003.13590) 第3.2〜3.4節 | 半荘の最終報酬予測、完全情報を使う訓練から通常入力への移行、対局時の適応 | V03・V04・S05。局収支の符号と終局の得失は違う。特権教師を検討する場合も、推論からの分離を先に証明する。学習方式や規模の再現は別判断 |
| Equim-chan, [Mortal](https://mortal.ekyu.moe/) [公開model.py](https://github.com/Equim-chan/Mortal/blob/0cff2b52982be5b1163aa9a62fb01f03ce91e0d2/mortal/model.py) | `DQN` は合法手マスクを使い、`GRP` は4人の順位順列24通りの出力を各席の順位確率へ変換 | F03・V04。行動比較と順位分布の表現を分ける例。素点も含む配点には順位だけでは足りない。公開コードと稼働モデルの一致は未確認 |
| [Understand Miai](https://riichi.miai.moe/understand)（開発者資料）と[Projectの調査記録](../research/miai.md) | 今回は原ページを再取得できず、2026-12-11更新分についてProjectに残る記録を参照。配点の異なるモデル、方策への一致と推定pt損失の区別が紹介されている | V04・X02。継続方策・配点・誤差の分からない外部採点を正解にしない。公開説明と#399の稼働版の同一性、効果量は独立検証していない |

## 総合判断

戦術書は比較すべき違いを挙げ、分解型の研究は失敗箇所を切り分ける方法を示す。一体型の学習や報酬予測は、境界をまたぐ価値を扱う別の選択肢になる。いずれも、lisjongで「専門家を増やすと強くなる」「強豪に役の比率を合わせればよい」とまでは示さない。

v0.1の提案は、**測定では分け、実装の分け方は比較で決める**こと。共同で効く二つの変更は相互作用まで測るか、統合版の効果だけを報告する。[#399の探索](https://github.com/lisbun/lisjong/issues/399)と[Learning #74](https://github.com/lisbun/lisjong-project/issues/74)の共通点は、同じ条件でどの行動を変える余地があるかという問いにある。

外部論文・技術資料の閲覧と、ソース・モデル・牌譜の取得、実行、教師利用、再配布は各々別の判断。[Project #86](https://github.com/lisbun/lisjong-project/issues/86)と出所ごとの利用条件を参照する。
