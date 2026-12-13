# gbp-stfiler-auto

サンフィレール岡崎のGoogleビジネスプロフィールに、月・木の10時台に1本ずつ投稿する。

- 投稿の文面：bank/stfiler.json（id・テーマ・リンク先・タイトル・本文）。上から順に、まだ出していないものを出す
- 画像：images/stfiler/<テーマ>/ から1枚
- 止める：venues.json の enabled を false にする
- 投稿の履歴：history/stfiler.json
- 作成：2026-12-12 &D（gbp-mirabell-auto を元に、自動補充は外した。文面は人が確かめたものだけを入れる）
