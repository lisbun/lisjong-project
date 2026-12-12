# ユーザーの確認・判断を要する事項

## [Arena #571](https://github.com/lisbun/lisjong-arena/issues/571) の12時間分の請求

11月9〜10日 UTCの12h runは実行・回収・teardown済み。後半約7.8時間の監視欠落は記録済み。pilotの約USD 0.036（按分含む）と区別し、ユーザー管理のCost Explorer等で12h分の最終請求を照合して終了判断を記録する。認証情報は共有しない。未照合なら#571を開いたままにし、請求・残額不明の新規課金は開始しない。無課金の作業は進められる。

## [#142](https://github.com/lisbun/lisjong-project/issues/142) の保護整備

Playの必須CI設定、Learningの非公開を保ったmain保護・必要CI・秘密情報と禁止artifact対策の整備には個別判断が必要。設定・権限・契約プラン・公開範囲は変更しない。未成立なら両repoの#106は保留し、対象PRのmerge / closeは個別承認に限る。
