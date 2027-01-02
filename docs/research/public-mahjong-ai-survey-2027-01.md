# 公開麻雀AIの横断調査（2027-01）

## 1. 結論

[Project #184](https://github.com/lisbun/lisjong-project/issues/184)の調査結果。**流用の価値が高いのは次の3つ。** どれも取得と実行には事前承認が要る（9章）。

| 順 | 対象 | lisjongでの使い道 | lisjong-studyでの使い道 |
| --- | --- | --- | --- |
| 1 | **Epsilon-Prism v4.0**（コードGPL-3.0、重みMIT） | Miaiと別に育った強いAIとして、固定の対戦相手にする。教師の候補にもなる | 手ごとの価値の差を示す参照AI。局面を変えて解析し直す「もしも」 |
| 2 | **yamawake-mahjong-arena**（MIT） | 途中の局面から打ち直す`play_out`を、[#155](https://github.com/lisbun/lisjong-project/issues/155)の分岐評価の試験に使う。採点・待ち・合法手の照合 | 「別の牌を引いたら」「この手なら何点か」の計算の照合 |
| 3 | **PxR**（コードMIT、重みはv1.3からMIT、v1.2まではCC BY-NC 4.0） | 相手の手牌の予測から山の残り枚数を出し、打牌に使う設計の実例。[#174](https://github.com/lisbun/lisjong-project/issues/174)・[#166](https://github.com/lisbun/lisjong-project/issues/166)の参考 | 判断の照合に使うAIの候補。v1.2までの重みは非営利に限られる |

- Hydraは重みが公開されておらず、ライセンスの表示もない。設計の着想だけを使う。
- Mushin、KAI、mayumiは、公開された本体も重みも見つからなかった。
- 引き継ぎ資料になかった発見は、PxRの本体の公開、yamawake、Epsilon-Prism v4.0の3つ。v4.0は調査当日の2027-01-01に公開された。

## 2. この調査の読み方

- 確認日は2027-01-01 UTC。公開ページとソースを読んだだけで、**重み・実行物の取得、外部コードのclone・実行、対局、学習はしていない。**
- 強さ・速さ・一致率は、断りがなければ作者の公表値。独立に確かめたものはない。ハッシュもページに書かれた値で、照合していない。
- 「推測」と書いた箇所以外は、リンク先の版で確かめた。RiichiLab上の同名botと公開版が同じモデルかどうかは、どのAIでも未確認。
- **2027-01-02 追記**：PxRの重みv1.3が公開され、v1.3からMITになった。1・3・6・8章のPxRの重みの条件だけを更新した。PxRの構造（4・5・7章）はv1.0.1を読んだ結果のままで、v1.1.0との差は確認していない。
- ライセンスの読み取りは法的な判断ではない。使う前に、対象の版の原文を読み直す（[#86](https://github.com/lisbun/lisjong-project/issues/86)、[ADR 0003](../decisions/0003-external-research-source-use-boundary.md)）。
- 参考資料であり、採用、取得、実行、計画の変更を承認するものではない。

## 3. 公開状況と利用条件

| 対象（確認した版） | 公開されているもの | コード | 重み | 判断 |
| --- | --- | --- | --- | --- |
| [Epsilon-Prism 4P v4.0](https://github.com/KoutaChan/Epsilon/releases/tag/epsilon-prism-4p-v4.0)（`1332c80`） | 学習・対局・解析のコード、重み3種、解析アプリ | GPL-3.0 | MIT | **候補** |
| [yamawake-mahjong-arena v0.21.1](https://github.com/ShintaroMinami/yamawake-mahjong-arena/tree/bfc2fb8ad21f0811728175e1cfddab602e638ce3)（`bfc2fb8`） | 対戦環境、打ち直し、軽量bot 2種 | MIT（取り込んだRiichiEnvはApache-2.0） | 軽量bot `suzume` を同梱。教師はMortal-S42 | **候補**。`suzume` は教師に使わない |
| [PxR v1.0.1](https://github.com/ShintaroMinami/pxr-mahjong/tree/87a59b08f2e199198b21c0bf1d6786254922ad87)（`87a59b0`） | 推論コード、重み3版（v1.0〜v1.2、各約730万パラメータ） | MIT | CC BY-NC 4.0 | 設計の参考。重みは非営利に限る |
| [PxR v1.1.0](https://github.com/ShintaroMinami/pxr-mahjong/releases)（`eb0e584`、2027-01-02公開） | [重みv1.3](https://github.com/ShintaroMinami/pxr-mahjong/releases/tag/models)（約730万パラメータ。RiichiLabの牌譜で学習し直した後、自己対戦。既定の重み） | MIT | **v1.3からMIT**。v1.0〜v1.2はCC BY-NC 4.0のまま | 設計の参考。重みの利用は未判断（8章） |
| [Mikiri v2613](https://github.com/nanomena/mikiri/releases/tag/v2613)（`5437f90`） | 推論エンジン、Miaiの重み | MIT | Miai Model License 1.0 | v2612をM1の教師に使った。[Miaiの調査](miai.md)の10章に差分を記録 |
| [Hydra](https://github.com/NikkeTryHard/hydra/tree/4030f6ade836dc32825cf502fd0a520c788786ef)（`4030f6a`） | 学習・探索・評価のコード | **表示なし** | **非公開**（READMEに明記） | 着想だけ |
| [Akagi v3.9.1](https://github.com/shinkuan/Akagi/tree/v3.9.1)（`f765416`） | 対局支援アプリ、小さな内蔵モデル | Apache-2.0 | 同左（天鳳の牌譜の模倣学習） | 使わない（8章） |
| [Mortal](https://github.com/Equim-chan/Mortal/tree/0cff2b52982be5b1163aa9a62fb01f03ce91e0d2)（`0cff2b5`） | 学習・推論のコード。作者の重みは非公開 | AGPL-3.0 | 第三者の重みだけ | [#86](https://github.com/lisbun/lisjong-project/issues/86)のHOLDを維持 |
| [Kanachan](https://github.com/Cryolite/kanachan/tree/5c9ed7c9cfa431c5038641fd4179c417bcef009e)（`5c9ed7c`） | 学習コード | 表示が見つからない | 見つからない | [#46](https://github.com/lisbun/lisjong-project/issues/46)の調査から変化なし |
| Mushin、KAI、mayumi | 見つからない | — | — | 公開を待つ |

補足:

- **Mushin**：作者とされるshinkuanの公開リポジトリの一覧に、この名前のものはなかった。Akagiの内蔵botは「人の打ち方をまねる小さなモデルで、最強を目指すものではない」と説明されている。有料のクラウド推論のモデル名は書かれていない。
- **KAI**：sadtreapの公開リポジトリにも、関連する組織KAI-MJにも、本体はなかった。[mahjong-paifu-viewer](https://github.com/sadtreap/mahjong-paifu-viewer)（MIT）は天鳳・mjaiの牌譜をブラウザーだけで再生する。[nanikiru-gen](https://github.com/sadtreap/nanikiru-gen)は何切る問題の画像を作る1ページのツールで、ライセンスの表示がない。
- **mayumi**：作者とされるkutakaloveのアカウントに、公開リポジトリはなかった。

## 4. 値の意味と系統

### 出力する値は、AIごとに意味が違う

| AI | 手ごとの値 | 注意 |
| --- | --- | --- |
| Epsilon-Prism | **その手の価値。** 選択もこの値だけで決まる | 画面の確率は、価値の差を見やすくするために作った[表示用の値](https://github.com/KoutaChan/Epsilon/blob/1332c80e955569374493aa52749fc731830d41c6/epsilon-prism/src/main/java/com/epsilon/prism/inference/PrismPolicy.java)。打つ確率ではない |
| Miai | 打つ確率 | pt損失の推定も確率の比から計算している（[Miaiの調査](miai.md)の3章） |
| PxR | 打つ確率（121種の行動） | 公開APIが返すのは選んだ手だけ。確率を取り出すには内部の関数を使う |
| Mortal | 学習で得たQ値 | 重みごとに尺度が違う |

- 確率と価値を平均しない。並べて見せる時は、AIごとに値の名前と単位を付ける。
- 「Epsilonの確率が20ポイント高い」を、Miaiの確率差と同じ基準で選問に使わない。

### 同じ系統の一致は、独立した根拠にならない

| 系統 | 属するもの |
| --- | --- |
| Miai | Miai A / B / C / H、**lisjongのM1**（教師がMiai B） |
| Mortal | 第三者の重み（298k、582500、S42）、**suzume**（S42の蒸留） |
| Epsilon | v2〜v4。AttackとDefenceはBalanceから続けて学習 |
| PxR | RiichiLabの対局ログで学習した後に自己対戦。ログにMiaiやEpsilonのbotの手が入っていた可能性がある（推測） |

M1の強さをMiaiとの一致や対戦だけで測ると、系統の偏りが残る。Epsilonは人の牌譜を使わず自己対戦だけで学習したと説明されており、独立した相手として価値がある。

## 5. lisjongに使えるもの

### 5.1 Epsilon-Prism v4.0：固定の対戦相手と、教師の候補

3モデルは同じ大きさ（約940万パラメータ）で、順位の配点だけが違う。

| モデル | 1着〜4着の配点 | 自己対戦（作者公表） |
| --- | --- | --- |
| Attack | 50 / 10 / −10 / −30 | Balanceから約730万半荘 |
| Balance | 30 / 10 / −10 / −30 | ゼロから約6,600万半荘 |
| Defence | 90 / 45 / 0 / −135 | Balanceから約730万半荘 |

- **Attackの配点は、lisjongの標準ルールの順位点と同じ。** ウマ30/10/−10/−30にトップ取り（オカ）20を足すと50/10/−10/−30になる。違いは、lisjongの評価には素点も入ること。Miai Bの配点は[45/15/−15/−45](https://github.com/nanomena/mikiri/blob/05481ce19ef2c0ad3bc366204fa2584005a33796/README.md)（素点は別）で、1着と2着の差がこれより小さい。
- 重みはMITなので、対戦・学習・再配布の制限が最も少ない。対局の支援、大会、賭博に使わないことは作者のお願いで、ライセンスの条件ではないと書かれている。
- CPUだけで打てる。Java 21が要り、初回に推論ライブラリ（約0.2GB）を自動で取得する。旧版v760は、別の開発者のノートPCで[往復平均約12.4ミリ秒](hajikenine-bot-development.md)だった。v4.0はモデルが約5倍大きく、時間は未確認。
- コードはGPL-3.0なので、lisjong（MIT）へ取り込まず、別のプロセスとして動かす。
- 教師にする場合、行動の確率ではなく価値の差が手に入る。Miaiの確率をまねたM1とは、学習の目標を作り直す必要がある。

ソースで見つけた特徴量の考え方（GPLのため、コードは写さない）:

- [ReadingFacts](https://github.com/KoutaChan/Epsilon/blob/1332c80e955569374493aa52749fc731830d41c6/epsilon-prism/src/main/java/com/epsilon/prism/input/ReadingFacts.java)：相手の手が**最後に変わった後**に通った牌を数える。ツモ切りは手が変わらないので区切らない。[lisjong #421](https://github.com/lisbun/lisjong/issues/421)の入力は「相手の最後の打牌より後」と「立直より後」で、ツモ切りが続いた間に通った牌を区別していない。**次の版の入力の候補になる。** ただし、見逃しや役なしの可能性が残るので、確実に安全な牌とは扱わない。
- [ScoreLadder](https://github.com/KoutaChan/Epsilon/blob/1332c80e955569374493aa52749fc731830d41c6/epsilon-prism/src/main/java/com/epsilon/prism/input/ScoreLadder.java)：直撃・他家からのロン・ツモのそれぞれで、上の順位に届く和了の大きさを入れる。#166のE2（相手別の逆転受入）に対応する。

### 5.2 yamawake：分岐評価と照合の道具

[`play_out`](https://github.com/ShintaroMinami/yamawake-mahjong-arena/blob/bfc2fb8ad21f0811728175e1cfddab602e638ce3/docs/play_out_spec.md)は、牌譜の途中の局面から候補の手を1つずつ打たせ、局の終わりまで進めて点数の変化を返す。見えない牌は、指定するか乱数で埋める。[分岐評価の案](https://github.com/lisbun/lisjong-project/issues/155#issuecomment-8080848240)のうち、「同じ牌山で一手だけ替えて局末まで比べる」部分に当たる。

- 作者の確認では、対局を途中で切って打ち直した10,324局面のすべてで、その後の進行が元の対局と一致した。
- 速さはM4 Proの1コアで1秒166回。この値なら、1,000局面×2手×64通りで約13分になる（128,000÷166からの概算。lisjongの環境では未測定）。
- 席ごとに専用のツモ列を割り当てて運の差を減らす「分割牌山」もある。

**足りない点。** 先に確かめないと、分岐評価の道具として採用できるかは決まらない。

- 続きを打つのは内蔵の軽いbotだけ。**M1やStableに続きを打たせる機能はない。** 案の「軽い継続方策と強い継続方策を比べる」のうち、軽い側だけを担える。
- 局の終わりまでで、半荘の終わりまでは打たない。
- 配布版はPython 3.11〜3.13用で、lisjongの3.14にはない。別環境で動かすか、自分でビルドする。
- 土台はRiichiEnv 0.4.8の改造版で、Arenaは0.4.12、正式な比較はlisjong-engineを使う。合法手と精算の一致を、合成局面で先に照合する。観測の項目にも版の違いがある（5.4の最後の行）。

照合に使える関数: `score_wins`（和了の点数）、`hand_waits`、`legal_actions`、`observations_after_draw`（引く牌を替えた観測）。#166の待ち別採点の試作で、別の実装との答え合わせに使える。

軽量botの [`suzume`](https://github.com/ShintaroMinami/yamawake-mahjong-arena/blob/bfc2fb8ad21f0811728175e1cfddab602e638ce3/docs/suzume.md) は、押し・副露・立直の強さを数値で変えられる。打ち方の違う相手を作り、M1が特定の打ち方に弱くないかを調べる用途に向く。強さは第三者のMortal（298k）とほぼ同じと公表されている。教師のMortal-S42がAGPLのコードと天鳳・雀魂の牌譜に由来するため、**対戦相手や診断に限り、教師にはしない。**

### 5.3 PxR：相手の手牌の予測を打牌につなぐ設計

PxRは、公開情報から次の順に計算する（[reader.py](https://github.com/ShintaroMinami/pxr-mahjong/blob/87a59b08f2e199198b21c0bf1d6786254922ad87/src/pxr_mahjong/model/reader.py)、[policy.py](https://github.com/ShintaroMinami/pxr-mahjong/blob/87a59b08f2e199198b21c0bf1d6786254922ad87/src/pxr_mahjong/model/policy.py#L96-L144)）。

1. 他家3人について、牌の種類ごとの枚数（0〜4枚）の確率を出す。見えない牌を一様に配った時の確率を出発点にし、そこからのずれだけを学習する。
2. 聴牌、待ち、ロンされた時の支払いも同時に予測する。正解（実際の手牌）は学習の損失だけに使う。
3. 「見えていない枚数 − 他家の期待枚数」を、山に残る枚数の予測とする。
4. その枚数で受入を数え直し、打牌と鳴きの入力にする。

lisjongの [`NonPlayerHiddenBelief`](https://github.com/lisbun/lisjong/blob/main/src/lisjong/belief/non_player_hidden_belief.py) と3の式は同じ。**違いは、予測を方策の入力へ実際に使っていること。** #155の候補「予測の追加」で、次の小さな比較を設計できる。

- 入力の受入を、見えていない枚数で数えたものと、予測した山の枚数で数えたもので比べる。
- 一様に配った場合からのずれだけを学ばせる形は、少ない牌譜でも崩れにくい可能性がある（推測）。

[wait_points.py](https://github.com/ShintaroMinami/pxr-mahjong/blob/87a59b08f2e199198b21c0bf1d6786254922ad87/src/pxr_mahjong/features/wait_points.py)は、聴牌になる打牌ごとに、ダマと立直、ロンとツモの平均点を計算する。#166のA2・C4にそのまま対応する実例で、MITなので条件を守れば参照・流用できる。

効果の大きさは公表されておらず、どの部品が強さに効いたかは分からない。

### 5.4 評価と学習の教訓

| 出所 | 内容 | lisjongでの使い方 |
| --- | --- | --- |
| [TanyaoDojo](https://huggingface.co/Twu31/TanyaoDojo)（作者報告） | 学習の配点と評価の配点が食い違い、4着の重みが約3分の1になっていた。4,000局の対戦では差が誤差に埋もれたが、同じ局面での立直率の変化はすぐ見つかった | 次の強化では、教師の配点と評価の配点を先に並べて書く。対局の前に、固定した局面で打ち方の変化を見る |
| Hydra | 同じ牌山で席を入れ替え、さらに運の影響を差し引いて（AIVAT）、少ない半荘で強さを比べる | [#134](https://github.com/lisbun/lisjong-project/issues/134)は保留のまま。再開する時の参考 |
| Hydra | 隠れた手牌を、枚数の合計が必ず合う形で推定し、そこから可能な牌の配置を作り出す | 分岐評価で「観測から可能な山を複数作る」方法の参考 |
| [Akagi](https://github.com/shinkuan/Akagi/blob/v3.9.1/native_bot/src/adapt.rs) | RiichiEnv 0.4.8の `Observation.last_discard` には、牌ではなく捨てた人の席が入っている | Arenaは0.4.8用の読み替えを持ち、今使う0.4.12では牌が入ることをテストしている。影響はない。0.4.8を使うyamawakeやPxRと観測を受け渡す時だけ注意する |

## 6. lisjong-studyに使えるもの

`lisjong-study` は非公開なので、ここには一般的な使い道だけを書く。現在の設定に対する具体的な提案は、`lisjong-study` のIssueに残す。

| 順 | 使えるもの | 内容 | 条件 |
| --- | --- | --- | --- |
| 1 | Epsilonを照合に加える | Miaiと独立した系統の意見になる。全候補の価値の差が出るので、「僅差か、大きな損か」を示せる | 取得と実行の承認。本人用に限る |
| 2 | Epsilonの「もしも」 | 河・ドラ・手牌・点数・本場などを変えて解析し直せる。「点差が違えば答えは変わるか」という類題の候補を探せる | 同上。変えた局面が実際に起こり得るかは別に確かめる |
| 3 | 照合に使うAIの来歴の記録 | 重みの入手先、ハッシュ、ライセンスを残す。PxRは版ごとに条件が違い（v1.2まで非営利、v1.3からMIT）、Mortalは第三者の重みごとに条件も系統も違う | 手元の記録の確認だけなら承認は不要 |
| 4 | yamawakeで答え合わせ | 教材に載せる点数・待ち・合法手を、別の実装で確かめる | 取得と実行の承認 |
| 5 | 人の打ち方の基準値 | suzumeの文書に、鳳凰卓で500半荘以上打った1,233人の副露・立直・押しの強さの中央値がある。自分の打ち方を比べる目安に使える | 数値の引用だけなら承認は不要。suzumeの尺度での値なので、計算方法を合わせてから比べる |

Epsilonの解析は、[子プロセスとして起動し標準入出力でやり取りする形](https://github.com/KoutaChan/Epsilon/blob/1332c80e955569374493aa52749fc731830d41c6/epsilon-reviewer/backend/src/main/java/com/epsilon/reviewer/StdioMain.java)で使える。画面のアプリ（244MB）は要らない。

守ること:

- AIの多数決を正解にしない。同じ系統のAIを別々の根拠として数えない（4章）。
- 欠測を「不一致」と数えない。
- 価値の差から理由を断定しない。解説は、点数・受入・現物など計算で確かめられる事実から書く。
- [#169の決定](https://github.com/lisbun/lisjong-project/issues/169#issuecomment-8217476408)のとおり、外部AIの出力を含むものは本人用に限る。公開版の解析はlisjongに差し替える。

## 7. 相手の手牌や山を明示的に予測しているか

[#174](https://github.com/lisbun/lisjong-project/issues/174)の調査項目への答え。「出力なし」は、確認したソースに専用の出力が見当たらないという意味で、内部で何も読んでいないことを示すものではない。

| AI | 手牌 | 待ち・放銃 | 山 | 使う場所 | 精度の公表 |
| --- | --- | --- | --- | --- | --- |
| PxR | 牌種ごとの枚数の分布 | 聴牌、待ち、支払い | 期待枚数（王牌を含む） | 打牌・鳴きの入力 | 見つからない |
| Hydra（B-Net） | 枚数の合計を守る同時分布 | 3人分の待ちを先に予測 | 未確認 | 探索で使う可能な手牌の生成 | 未確認 |
| Miai / Mikiri | 出力なし | 牌別・相手別の危険度、局の終わり方 | 出力なし | 解析の画面 | 見つからない |
| Epsilon-Prism | 出力なし（出力は手の価値） | 通った牌などを入力の特徴にする | 未確認 | 打牌の入力 | 見つからない |
| Mortal | 出力なし（学習中だけ相手の手牌を見る仕組みはある） | 出力なし | 出力なし | — | — |
| lisjong | 牌種ごとの期待枚数 | 待ち、放銃率（3/15区分が合格） | 残余の期待枚数を計算できる | 解析。M1には未使用 | [#258](https://github.com/lisbun/lisjong/issues/258)、[#421](https://github.com/lisbun/lisjong/issues/421) |

- **PxRの「山」は、ツモる山と王牌を分けていない。** #174が求める「通常山の期待枚数」には、残り枚数の比で按分する計算がさらに要る。
- 王牌を分けて予測する例は見つからなかった。
- 山の予測の精度を公表しているAIも見つからなかった。#174の測定は、他のAIの数値を目標にできず、一様に配った場合との比較を基準にする必要がある。
- Suphxは今回確認していない。

## 8. 使わないもの、止めるもの

| 対象 | 理由 |
| --- | --- |
| Hydra・Kanachan・nanikiru-genのコードの流用 | ライセンスの表示がない。公開されていても、写したり改変したりする許可とは読めない |
| GPL・AGPLのコード（Epsilon、Mortal）の取り込み | lisjongはMIT。別のプロセスとして使うか、着想だけを使う |
| Mortalの第三者の重みを教師にする | 学習データの権利とAGPLの及ぶ範囲が不明。#86のHOLDを維持する。suzumeも同じ扱い |
| PxRの重みをlisjongの学習に使う | v1.2までは非営利に限られ、lisjongのMITでの公開と両立するかを判断できない。v1.3からはMITで、この理由は当てはまらない。使うかどうかは未判断で、取得には事前承認が要る（[#86](https://github.com/lisbun/lisjong-project/issues/86)） |
| PxRの重みファイルを、そのまま読み込む | [読み込み方](https://github.com/ShintaroMinami/pxr-mahjong/blob/87a59b08f2e199198b21c0bf1d6786254922ad87/src/pxr_mahjong/play/player.py#L81)が、ファイルに仕込まれたコードを実行し得る設定になっている。2027-01-02時点のmainでも同じ（`weights_only=False`）。lisjongの規則に反する。使うなら隔離した環境で、コードを実行しない形式に変換する |
| 出所の違う複製（Mortal-S42の転載など） | 同じ名前の複製がある。使う場合は原本 [haor/Mortal-S42](https://huggingface.co/haor/Mortal-S42) の版とハッシュを固定する |
| Akagi | 実際の対局を支援・自動操作するアプリ。内蔵モデルは強豪の代わりにならず、強いモデルは有料の外部送信になる |
| 牌譜の配布物（[tenhou-to-mjai](https://github.com/NikkeTryHard/tenhou-to-mjai)のデータなど） | 鳳凰卓の牌譜を含む。取得は事前承認が要り、天鳳の牌譜を学習に使える根拠も確認していない |
| 全候補の実装 | この表は選択肢の記録。具体的な用途が決まったものだけを扱う |

## 9. 承認が要る次の一手

どれか1つを選ぶか、見送るかをユーザーが決める。選ばれるまで取得も実行もしない。費用はいずれも0円の想定で、手元のPCで行う。

| 案 | すること | 分かること | 承認が要るもの |
| --- | --- | --- | --- |
| **A. Epsilonの接続確認（推奨）** | v4.0のAttackとBalanceを取得し、ハッシュを照合。合成局面で入力・合法手・応答時間を確かめる | M1の次の比較で、独立した強い相手として使えるか。lisjong-studyの照合AIにもなる | 重み・実行ファイル・Java 21・推論ライブラリの取得と実行 |
| B. yamawakeの照合 | 隔離した環境で動かし、合成局面の採点・待ち・合法手をlisjongの結果と比べる。合えば、分岐評価の小さな試験を別に計画する | #155の分岐評価を、自作せずに試せるか | パッケージの取得と実行 |
| C. lisjong-studyに限ってEpsilonを使う | 本人用の環境で、保存済みの対局をEpsilonでも解析し、選問がどう変わるかを見る | 照合AIを増やす意味があるか | Aと同じ取得と実行。本人の牌譜を手元で読み込むこと |

**Aを推す理由。** 今の目標は強豪AIに並ぶことだが、手元にある強い相手は、M1の教師であるMiaiか、利用条件がはっきりしないMortalの第三者の重みだけ。Epsilonは重みの条件が明確で、系統が独立し、Attackの順位点がlisjongの評価と同じ。取得したものはCにも使える。対局（M1対Epsilon）は、Aの結果を見てから別に計画し、承認を得る。

承認なしで進められるもの:

- [lisjong #421](https://github.com/lisbun/lisjong/issues/421)の次の版の案に、「手が最後に変わった後に通った牌」を入力の候補として加える（5.1）。
- #174・#152の設計に、PxRの「一様からのずれを学ぶ」形と、予測を受入に使う形を候補として加える。
- #166の待ち別採点の試作で、PxRの `wait_points` の項目分けを参考にする。
- lisjong-studyで使う外部AIの、入手先・ハッシュ・ライセンスの記録を補う。

## 10. 未確認のこと

- 各AIの強さ。Epsilon v4.0の成績は画像だけで公開され、数値を読めていない。
- Epsilon v4.0のCPUでの応答時間とメモリ。作者の説明では約2GB。
- Epsilonの学習の損失に、手牌の予測が含まれるか。価値を出すネットワークの定義だけを読んだ。
- RiichiLabのbotと公開版の対応（Epsilon-PrismのBalance・u4、PxRの7M latestなど）。
- HydraのB-Netの精度と、手牌推定を探索に使った時の効果。
- 引き継ぎ資料のRiichiLabの順位。認証情報を使わないため、取得し直していない。
