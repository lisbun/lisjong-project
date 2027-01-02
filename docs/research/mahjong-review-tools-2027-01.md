# 麻雀の検討・練習ツールの調査（2027-01）

## 1. 結論

[Project #189](https://github.com/lisbun/lisjong-project/issues/189)の調査結果。[公開麻雀AIの横断調査](public-mahjong-ai-survey-2027-01.md)（#184）と[練習・検討ツール3例](../study-training-examples.md)の続きで、強豪AIの作者などが作ったツールを、lisjong-studyに使えるかという目で調べた。

**いま一番役に立つのは、コードよりも4つの考え方。** どれも自作でき、作者の許可も新しい依存も要らない。

| 順 | 取り入れる考え方 | 参考にしたもの |
| --- | --- | --- |
| 1 | 反省する局面を「全AIが同じ手で一致し、自分だけ違う」「AIも割れる難問」に分ける | mahjong-ai-review |
| 2 | 選んだ局面の条件を1つだけ変え、類題を作る | Epsilonの「もしも」 |
| 3 | 放銃率を待ちの形ごとに分け、「なぜ危ないか」を見せる | killer_mortal_gui |
| 4 | 解説に、計算で確かめた数値の部品を差し込む | Kai |

- コードを使うなら、MITの**mahjong-paifu-viewer**（KAIの作者）が第一候補。天鳳の牌譜を読む必要が出た時に使う。今は急がない。
- Miaiの公式Viewerのコードは、公開版に入れると該当部分のソース公開が要る（CPAL-1.0）。画面は自作し、考え方だけを使う。
- **今すぐ作者に許可を求める必要があるものはない。** ライセンス表示のない2つ（`nanikiru-gen`、Kai）は、必要な機能を自作できる。

## 2. この調査の読み方

- 確認日は2027-01-02 UTC。公開ページとソースを読んだだけで、取得・実行・取り込み・作者への連絡はしていない。画面は動かしておらず、ソース・説明・画面の文言から読み取った。
- 「本人用」は手元だけで使う場合、「公開版」はアプリやソースを他の人に渡す場合。本人用でも、利用規約や重みの条件には従う。
- ライセンスの読み取りは法的な判断ではない。使う前に、対象の版の原文を読み直す（[#86](https://github.com/lisbun/lisjong-project/issues/86)、[ADR 0003](../decisions/0003-external-research-source-use-boundary.md)）。
- 公開版の解析はlisjongに差し替える決定（[#169](https://github.com/lisbun/lisjong-project/issues/169#issuecomment-8217476408)）は変えない。この文書は採用・取得・実行を承認しない。

## 3. 利用条件と判定

| 対象（確認した版） | 作者 | コードの条件 | 本人用 | 公開版 |
| --- | --- | --- | --- | --- |
| [mahjong-paifu-viewer](https://github.com/sadtreap/mahjong-paifu-viewer/tree/c6153d1e3c979a25c8d1209e1f01d9f0d37aac6a) | sadtreap（KAI） | MIT | 使える | 使える（著作権表示と許諾文を残す） |
| [killer_mortal_gui](https://github.com/killerducky/killer_mortal_gui/tree/9f85c6ba7c554ad5957ed01e1dc36c7f3064ce40) | killerducky | MIT | 使える | 自作部分は同上。READMEは、受入・向聴の計算の出所に[GPL-3.0のリポジトリ](https://github.com/Euophrys/mahjong-discord-bot)を挙げるので、その部分は使わない |
| [miai-ui](https://github.com/nanomena/miai-ui) | nanomena（Miai） | MIT、意匠はCC BY 4.0 | 使える | 使える（意匠は作者名・リンク・変更の表示） |
| [majiang-ui](https://github.com/kobalab/majiang-ui/tree/fd81f4903b29b61af0443e2440b1f22416208b5b) | kobalab（電脳麻将） | MIT | 使える | 使える（同上） |
| [mjai-reviewer](https://github.com/Equim-chan/mjai-reviewer/tree/2dc5ec5c8b28517cfb45f57eb21536d9a8f67aa9) | Equim-chan（Mortal） | Apache-2.0 | 使える | 使える（許諾文、変更の表示など） |
| [Miai Riichi Viewer](https://github.com/nanomena/miai-riichi-viewer/tree/9728feedea7f18986bb0ddd79d57f22d36347419) | nanomena（Miai） | CPAL-1.0、意匠はCC BY 4.0 | 使える | 条件が重い（下記）。**着想だけにする** |
| [Epsilon Reviewer](https://github.com/KoutaChan/Epsilon/tree/1332c80e955569374493aa52749fc731830d41c6/epsilon-reviewer) | KoutaChan（Epsilon） | GPL-3.0 | 別プロセスで使える | MITのコードに混ぜない。**着想だけ** |
| [mahjong-ai-review](https://github.com/skdrums/mahjong-ai-review/tree/7284478747529f59d6c20c4fe297f28f0d189b0b) | skdrums | AGPL-3.0 | 別のアプリとして使える | 同上 |
| [mahjong-review-engine](https://github.com/clincl/mahjong-review-engine/tree/07ed6cd5371277b1cc223707a91f910a5f0fcc53) | clincl | AGPL-3.0 | 同上 | 同上 |
| [Kai](https://github.com/jong-pro/kai/tree/d2629058169831bab0bd1b1b4814359f9662bb76)（RiichiLabのKAIとは別） | jong.pro | **表示なし** | 公開サイトの利用だけ | 許可が必要。**着想だけ** |
| [nanikiru-gen](https://github.com/sadtreap/nanikiru-gen/tree/cea0fe9100c30e3fe513852bfc5076dc6c92a4e3) | sadtreap（KAI） | **表示なし** | 公開サイトの利用だけ | 許可が必要。自作のほうが早い |
| [何切る研究室](https://github.com/mikaku-saikyo/mahjong_coach/tree/134ea6a957c489ed3672a517671f2b455ce220c7) | mikaku-saikyo | 自作部分は**表示なし**。同梱のMiaiの重みは専用の条件 | 公開サイトの利用だけ | 着想だけ |

- **CPAL-1.0の条件。** 他の人に配る場合だけでなく、ネット越しに使わせる場合も配布と同じ扱いになり、元のコードと変更部分のソースを公開する。起動時には「Miai Mahjong」を目立つ形で表示する。別のコードと組み合わせた大きな作品では、この表示は要らないと作者が明記しているが、ソース公開の条件は残る（[条件の説明](https://github.com/nanomena/miai-riichi-viewer/blob/9728feedea7f18986bb0ddd79d57f22d36347419/LICENSES.md)）。
- **着想と写しを分ける。** 画面の流れや分類の考え方は自作で再現する。ソース、文言、画像、細かな配置は写さない。参考にしたものは、条件がなくても謝辞に書く。
- 牌の絵は、多くのツールがFluffyStuffのCC0素材を使う。lisjong-playも同じ素材なので、新しく借りる必要はない。

## 4. 参考になる点

### 反省する局面の選び方

[mahjong-ai-reviewの分類](https://github.com/skdrums/mahjong-ai-review/blob/7284478747529f59d6c20c4fe297f28f0d189b0b/src/core/queue.ts)は、AIとの不一致を4段に分ける。

| 段 | 意味 | lisjong-studyでの使い道 |
| --- | --- | --- |
| S | 全AIと不一致で、AIどうしは同じ手 | 最優先。答えが比較的はっきりした問題 |
| A | 2つ以上（全部ではない）のAIと不一致 | 次に出す |
| B | 全AIと不一致だが、AIも割れている | 正解を1つにせず、「何を重く見るか」を比べる問題 |
| C | 1つのAIとだけ不一致 | 既定では出さない |

[mahjong-review-engine](https://github.com/clincl/mahjong-review-engine/blob/07ed6cd5371277b1cc223707a91f910a5f0fcc53/src/mjtrainer/engine/schema.py)は、2つのAIがどちらも確率5%未満とし、かつ損失の推定が0.15 pt以上の手だけをミスとする。打ち方の好みの差を除くため。

「悪手」の線はツールごとに違う。

| ツール | 悪手とする条件 |
| --- | --- |
| Miai Riichi Viewer | [選択確率1%未満](https://github.com/nanomena/miai-riichi-viewer/blob/9728feedea7f18986bb0ddd79d57f22d36347419/riichi_runtime/game/review.py#L109) |
| Epsilon Reviewer | [第1候補と違い、かつ選択率5%未満](https://github.com/KoutaChan/Epsilon/blob/1332c80e955569374493aa52749fc731830d41c6/epsilon-reviewer/language/ja/replay.json#L21)。価値の差で判定する指標もある |
| mahjong-ai-review | 推奨度5%未満。差が0.2以上なら「不一致」 |

- **悪手率をツールの間で比べない。** しきい値も、確率の意味も違う。自分の推移は、同じAI・同じ版・同じ条件でだけ見る。
- 同じ系統のAIを複数の票に数えない（#184の4章）。段の分け方に使うAIは、系統の違うものに限る。

### 類題を作る

[Epsilonの「もしも」](https://github.com/KoutaChan/Epsilon/blob/1332c80e955569374493aa52749fc731830d41c6/epsilon-reviewer/protocol/scenario.ts)で変えられるのは、河の牌と手出し・ツモ切り、ドラ表示牌、手牌、各自の点数、本場、供託。変更のせいでフリテンや一発などの状態が変わる時は警告する。

- 類題では1か所だけを変える。例：点差、ドラ、通った牌の順番。
- 変えた局面が実際に起こり得るか（同じ牌が5枚にならないか、立直後の手牌でないか）を、出題の前に検査する。
- 「答えが変わる条件」と「変わらない条件」の組にすると、答えの暗記と理解を分けられる。

Miaiの公式Viewerにも局面の編集、その場からAIに打たせる「Rerun」、自分で続きを打つ「Take over」がある。その先の結果は1回の偶然なので、正解の根拠にしない。

### 危険の理由を見せる

[killer_mortal_guiの計算](https://github.com/killerducky/killer_mortal_gui/blob/9f85c6ba7c554ad5957ed01e1dc36c7f3064ce40/README.md)は、立直者への放銃率を待ちの形ごとの和で示す。作者の例では、5m切り立直に対する2mの6.0%のうち、4.3%がカンチャン。「筋でも安全ではない理由」がそのまま見える。

- 材料は、見えていない牌から作れる組み合わせの数と、形ごとの重み。重みは天鳳の鳳凰卓の牌譜で調整した作者の値。
- 対象は立直者だけ。役、フリテン、副露・ダマは扱わない。
- lisjongの放銃率も待ちの形の内訳を持つ（[#421](https://github.com/lisbun/lisjong/issues/421)）。**表示の参考にし、数値はlisjongのものを使う。** 内訳が未提供の区分では、この欄を出さない。

Miaiの公式Viewerの棒グラフは、満杯の高さを[和了30%・放銃15%](https://github.com/nanomena/miai-riichi-viewer/blob/9728feedea7f18986bb0ddd79d57f22d36347419/miai/riichi/frontend/src/review/analysis.ts)に固定する。局面ごとに目盛りが変わらないので、棒の高さを局面の間で比べられる。

### 解説の書き方

[Kaiの設計](https://github.com/jong-pro/kai/blob/d2629058169831bab0bd1b1b4814359f9662bb76/docs/design/reviewer.md)は、ルールによる自動の良し悪しの判定をやめ、人のコメントに計算の部品（受入の枚数、打点）を差し込む形へ変えた。「9mなら受入20枚、4pなら12枚」のように、根拠を計算から取る。

- lisjong-studyでも、文章は「計算で確かめた事実」「AIの予測」「仮定付きの試算」を分け、数値は部品から差し込む。
- 本人が回答の後に一言メモと原因のタグを残す欄を、反省の入口にする。mahjong-ai-reviewも、原因のタグとメモを付けて次へ進む流れを採る。

### 結果と判断を分ける

[InjusticeJudge](https://github.com/Longhorn-Riichi/InjusticeJudge)は、「追いかけ立直に負けた」「ずっとイーシャンテンだった」など、運の悪い出来事を約40種類拾う娯楽用ツール。半荘の要約で「運の要素」と「直せる判断」を別の欄にすると、結果の悪さで判断を悪く見る誤りを減らせる。ライセンス表示が見つからないので着想だけを使う。

### 牌譜の読み込みと卓

[mahjong-paifu-viewer](https://github.com/sadtreap/mahjong-paifu-viewer/blob/c6153d1e3c979a25c8d1209e1f01d9f0d37aac6a/README.md)は、天鳳のXML、tenhou.net/6のJSON、mjaiを自動で見分け、ブラウザーの中だけで読む。

- 牌を指すと、見えている同じ牌をすべて囲む。残り枚数を数える練習にそのまま役立つ。
- 局・手順・視点を指定したリンク、画面の読み上げ、キー操作、320pxの画面に対応する。
- 牌譜の復元は `lisjong`、卓の表示は `lisjong-play` が担当する。使う場合もlisjong-studyに直接入れない。

### その他の部品

| 部品 | 使い道 | 判断 |
| --- | --- | --- |
| majiang-ui（MIT） | 牌譜の再生・編集、打牌の検討の画面部品 | 電脳麻将の形式への変換が要る。卓はPlayにあるので見送る |
| [MJHand](https://github.com/ShintaroMinami/MJHand)（MIT、PxRの作者） | 和了形の生成。点数計算や待ちの練習問題 | 練習の種類を増やす時の候補。手の出現頻度の出どころは未確認 |
| [fuhan](https://github.com/Cryolite/fuhan)（MIT、Kanachanの作者） | 符と翻の別実装による答え合わせ | 点数の教材を公開する前の照合候補 |
| miai-ui（MIT） | 共通の見出し・表・配色 | React前提。今の静的HTMLには合わない |

### 有料・外部のサービス

NAGA、雀魂のMAKA、極雀は、公開されたコードを見つけていない。Mortalは、作者の重みが非公開（#184）。機能の参考だけにする。

- NAGAのレポートには、一致率、部分点付きの評価、悪手率がある（[利用者の記録](https://riichinotes.blogspot.com/2023/06/reviewing-my-first-50-houou-games-with.html)の検索結果による。公式サイトは通信の設定で開けず、**機能の全体と利用規約は未確認**）。
- [Mortalの作者のFAQ](https://github.com/Equim-chan/mjai-reviewer/blob/2dc5ec5c8b28517cfb45f57eb21536d9a8f67aa9/faq.md)は、確率が低いことは「悪い手」ではなく「AIがその手に関心が薄い」ことを示す、と注意している。lisjong-studyの説明でも同じ区別を守る。
- mahjong-ai-reviewの説明では、極雀の規約は大量取得と結果の収集を禁じ、Miaiの評価用APIは牌譜の検討を用途に挙げていない。**自動での取り込みは作らない。**

## 5. 許可を求める場合

今は求めない。次の場合だけ、ユーザーが送るかを決める。

| 対象 | 求める場面 | 代わりの方法 |
| --- | --- | --- |
| Kai | 計算部品や記録形式を、そのまま使いたくなった時 | 受入・向聴・打点はlisjongで計算し、画面を自作する |
| nanikiru-gen | 問題の画像を、同じ見た目で書き出したくなった時 | CC0の牌画像から自作する |

依頼文の案（英語）：

> Hi, I'm building a small riichi mahjong study tool and would like to reuse part of [repository] ([files or feature]). I couldn't find a license in the repository. Would you be willing to add one (for example MIT), or to give permission for this use? I would credit you and link to your repository. If you'd rather not, that's completely fine. Thank you for sharing your work.

## 6. 次の一手

取得も許可も要らない。どれから作るかはユーザーが選ぶ。

| 案 | 内容 | 前提 |
| --- | --- | --- |
| **A. 「一致」と「難問」を分ける（推奨）** | 選問の結果に、AIが一致した問題か、割れた問題かを付ける。割れた問題は正解を1つにしない | 保存済みの解析だけで試せる |
| B. 条件を1つ変えた類題 | 合成例で、答えが変わる組と変わらない組を1組ずつ作り、局面の検査も加える | 本人の牌譜をAIで解析し直す場合は、手元のEpsilonを使う |
| C. 放銃率の理由の表示 | 待ちの形の内訳を、固定した目盛りの棒で出す | lisjongの内訳が提供できる区分だけ |
| D. 一言メモと原因のタグ | 回答の後に残し、復習の時に見せる | 学習記録の形式を変えるので、移行の確認が要る |

**Aを推す理由。** 新しい解析が要らず、変更が小さい。「AIと違う＝間違い」という誤解を最初に減らせ、B以降の問題を選ぶ基準にもなる。

## 7. 未確認のこと

- 各ツールの実際の画面、動作、応答時間。読んでいないソースにある機能。
- KoutaChan、shinkuan、NikkeTryHard、Equim-chan、smly、Cryolite、killerduckyのリポジトリ一覧は1ページ目だけを見た。
- NAGA、極雀、MAKAの公式の機能と利用規約。
- `AIPaiLab` は検索結果に出たが、ページが見つからなかった。
- miai-ui、MJHand、fuhan、InjusticeJudgeは確認日のmainを読み、版を固定していない。
- これらの機能が学習の効果を上げるか。どのツールにも、効果を測った記録は見当たらなかった。
