# 楽天の価格記録から見た「下がったまま」の机まわり商品（2026-11-30向け・2026-11-29時点の記録）

#PR この記事には楽天アフィリエイトのリンクが含まれます。

## 結論

2026-10-26から2026-11-29まで、楽天市場の机まわり商品 918 件の税込価格を毎日記録しました。そのうち、下の基準で「一時的な上下ではなく下がっている」と判定したのは 129 件です。
内訳は、最新価格が期間の中央値より5%以上低いもの 81 件、期間の初日より5%以上低い価格で止まっているもの 48 件です。
価格はすべて 2026-11-29 までの記録です。2026-11-30当日の価格・ポイント倍率は、この記録には含まれていません。買う前に商品ページで確認してください。

## 観測期間と取得条件

- 観測期間: 2026-10-26〜2026-11-29（35日間・記録 18855 点）
- 取得方法: 楽天市場APIにより日次自動記録した税込販売価格ログ（data/strata.db / price_history）
- 1日の扱い: 1商品・1日あたり1点（同日に複数回取得した場合は低い方の記録価格を採用）
- 含めないもの: 送料・ポイント還元・割引特典・在庫変動は集計対象外
- 商品の選び方: 工場が追跡している机まわりのジャンル（キーボード・マウス・モニター・チェア・デスク・オーディオなど）の検索結果。楽天市場の全商品ではありません
- 注意: 記載価格は各記録日時点の数値です。最新の販売価格・送料・在庫・仕様は各商品ページで確認してください。

## 「真の値下がり」の判定基準

- 観測点数が5点以上あること
- 最新の観測が 2026-11-29 から3日以内であること
- 次のどちらかを満たすこと
  - 中央値割れ: 最新価格が、観測期間の中央値より5%以上低い
  - 持続した値下がり: 最新価格が期間内の最低価格で、初日より5%以上低く、直近3点以上その価格以下が続いている
- 値上げしてから下げ直した見かけの割引を避けるため、比べる相手は「初日」だけでなく「期間の中央値」も使っています

## 判定に入った商品（20件を抜粋）

公式ストアと実績のある専門店を先に、カテゴリが偏らないように並べました。全件は同じフォルダの JSON にあります。

| カテゴリ | 商品 | 店舗 | 観測期間（観測日数） | 期間内最低 | 中央値 | 最新（記録日） | 中央値比 | 初日比 |
|---|---|---|---|---|---|---|---|---|
| デスク | デスク 昇降 高さ調節 昇降デスク 昇降式デスク 電動 FlexiSpot ew8 スタンディン… | FlexiSpot楽天市場店 | 2026-10-26〜2026-11-29（35日） | ¥32,760 | ¥46,800 | ¥32,760（2026-11-29） | -30.0% | -30.0% |
| デスク | スタンディングデスク 昇降デスク 電動 デスク セット FlexiSpot E7 オフィスデスク… | FlexiSpot楽天市場店 | 2026-10-26〜2026-11-29（35日） | ¥55,440 | ¥79,200 | ¥55,440（2026-11-29） | -30.0% | -30.0% |
| デスク | 昇降式デスク 電動 FlexiSpot E8 竹製 天板 幅140 昇降デスク 昇降テーブル お… | FlexiSpot楽天市場店 | 2026-10-26〜2026-11-29（35日） | ¥60,830 | ¥86,900 | ¥60,830（2026-11-29） | -30.0% | -30.0% |
| デスク | 昇降デスク 昇降テーブル 昇降式デスク FlexiSpot E8 オフィスデスク パソコンデスク… | FlexiSpot楽天市場店 | 2026-10-26〜2026-11-29（35日） | ¥46,200 | ¥66,000 | ¥46,200（2026-11-29） | -30.0% | -30.0% |
| デスク | 電動昇降デスク FlexiSpot E7 昇降デスク 電動 オフィスデスク セット パソコンデス… | FlexiSpot楽天市場店 | 2026-10-26〜2026-11-29（35日） | ¥51,590 | ¥73,700 | ¥51,590（2026-11-29） | -30.0% | -30.0% |
| チェア | メーカー在庫品 Steelcase ジェスチャー APモデル ウレタンキャスター(カーペット・堅… | WORKAHOLIC store | 2026-10-26〜2026-11-29（35日） | ¥139,844 | ¥199,778 | ¥139,844（2026-11-29） | -30.0% | -30.0% |
| チェア | ハーマンミラー アーロンチェア リマスタード Bサイズ グラファイト/ポリッシュドベース ポスチ… | アーロンチェア by THE CHAIR SHOP | 2026-10-26〜2026-11-29（18日） | ¥249,975 | ¥333,300 | ¥249,975（2026-11-29） | -25.0% | -25.0% |
| チェア | メーカー在庫品 Steelcase リープV2 APモデル ウレタンキャスター(カーペット・堅床… | WORKAHOLIC store | 2026-10-26〜2026-11-29（35日） | ¥140,235 | ¥186,980 | ¥140,235（2026-11-29） | -25.0% | -25.0% |
| キーボード・マウス | NuPhy｜ニューフィ キーボード Air75 V2(Cowberry・英語配列) ブラック b… | 楽天ビック(ビックカメラ×楽天) | 2026-10-26〜2026-11-29（35日） | ¥19,400 | ¥28,380 | ¥21,360（2026-11-29） | -24.7% | -24.7% |
| キーボード・マウス | NuPhy｜ニューフィ キーボード Air75 V2(Moss・英語配列) ブラック ba75v… | 楽天ビック(ビックカメラ×楽天) | 2026-10-26〜2026-11-29（35日） | ¥19,400 | ¥28,380 | ¥21,360（2026-11-29） | -24.7% | -24.7% |
| モニター・モニターアーム | BenQ｜ベンキュー USB-C接続 PCモニター Mac向けシリーズ MA270U-JP [2… | 楽天ビック(ビックカメラ×楽天) | 2026-10-26〜2026-11-29（35日） | ¥78,670 | ¥90,728 | ¥78,670（2026-11-29） | -13.3% | -19.0% |
| キーボード・マウス | ロジクール ワイヤレスマウス トラックボール MX ERGO S 無線 静音 Bluetooth… | ロジクール 公式ストア | 2026-10-26〜2026-11-29（35日） | ¥14,570 | ¥17,800 | ¥14,570（2026-11-29） | -18.1% | -18.1% |
| キーボード・マウス | ロジクール ワイヤレス キーボード KX700 MX KEYS mini 充電式 bluetoo… | ロジクール 公式ストア | 2026-10-26〜2026-11-29（35日） | ¥13,810 | ¥16,700 | ¥13,810（2026-11-29） | -17.3% | -17.3% |
| キーボード・マウス | ロジクール ワイヤレス キーボード MX KEYS mini for Mac KX700 US配… | ロジクール 公式ストア | 2026-10-26〜2026-11-29（35日） | ¥13,810 | ¥16,700 | ¥13,810（2026-11-29） | -17.3% | -17.3% |
| オーディオ | SONY｜ソニー ブルートゥースヘッドホン プラチナシルバー WH-1000XM5SM [オーバ… | 楽天ビック(ビックカメラ×楽天) | 2026-10-26〜2026-11-29（35日） | ¥45,440 | ¥50,490 | ¥45,440（2026-11-29） | -10.0% | -10.9% |
| オーディオ | SONY｜ソニー ブルートゥースヘッドホン ブラック WH-1000XM5BM [オーバーヘッド… | 楽天ビック(ビックカメラ×楽天) | 2026-10-26〜2026-11-29（35日） | ¥40,890 | ¥45,440 | ¥40,890（2026-11-29） | -10.0% | -10.9% |
| オーディオ | SONY｜ソニー ブルートゥースヘッドホン スモーキーピンク WH-1000XM5 PM [オー… | 楽天ビック(ビックカメラ×楽天) | 2026-10-26〜2026-11-29（35日） | ¥40,890 | ¥45,440 | ¥40,890（2026-11-29） | -10.0% | -10.9% |
| モニター・モニターアーム | 1000円OFF PCモニタースタンド 収納ラック 木製 pcデスク 天然木材 ウォールナット… | KOTO COCHI | 2026-11-05〜2026-11-29（25日） | ¥22,018 | ¥44,036 | ¥22,018（2026-11-29） | -50.0% | -50.0% |
| モニター・モニターアーム | 1000円OFF PCモニタースタンド 収納ラック 木製 pcデスク 天然木材 ウォールナット… | KOTO COCHI | 2026-11-05〜2026-11-29（25日） | ¥10,329 | ¥20,658 | ¥10,329（2026-11-29） | -50.0% | -50.0% |
| モニター・モニターアーム | 1000円OFF PCモニタースタンド 収納ラック 木製 pcデスク 天然木材 ウォールナット… | useful-store楽天市場店 | 2026-11-05〜2026-11-29（25日） | ¥17,212 | ¥34,424 | ¥17,212（2026-11-29） | -50.0% | -50.0% |

## 読み方と気になるところ

- 中央値比が0%に近く初日比だけが大きいものは、期間の早い時期に下がり、そのまま続いている商品です。直近に下がったわけではありません
- 中央値割れの商品は、ここ数日で下がった可能性があります。数日で戻ることもあるので、記録日を見てください
- 送料・ポイント還元・割引特典は含めていません。実際に払う金額は商品ページで確認してください
- 仕様・在庫・色やサイズの違いは記録していません。同じ商品番号でも、選ぶ型番で価格が変わることがあります
- 私はこれらの商品を使って確かめてはいません。ここにあるのは価格の記録だけです

## 商品ページ（楽天市場）

#PR 以下は楽天アフィリエイトのリンクです。

- デスク 昇降 高さ調節 昇降デスク 昇降式デスク 電動 FlexiSpot ew8 スタンディン…（FlexiSpot楽天市場店）: https://hb.afl.rakuten.co.jp/hgc/g00t68zo.mk75zb7f.g00t68zo.mk760e5b/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Floctek%2Feg8%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Floctek%2Fi%2F10000233%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- スタンディングデスク 昇降デスク 電動 デスク セット FlexiSpot E7 オフィスデスク…（FlexiSpot楽天市場店）: https://hb.afl.rakuten.co.jp/hgc/g00t68zo.mk75zb7f.g00t68zo.mk760e5b/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Floctek%2Fe7-c1407-all%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Floctek%2Fi%2F10000285%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- 昇降式デスク 電動 FlexiSpot E8 竹製 天板 幅140 昇降デスク 昇降テーブル お…（FlexiSpot楽天市場店）: https://hb.afl.rakuten.co.jp/hgc/g00t68zo.mk75zb7f.g00t68zo.mk760e5b/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Floctek%2Fe8%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Floctek%2Fi%2F10000288%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- 昇降デスク 昇降テーブル 昇降式デスク FlexiSpot E8 オフィスデスク パソコンデスク…（FlexiSpot楽天市場店）: https://hb.afl.rakuten.co.jp/hgc/g00t68zo.mk75zb7f.g00t68zo.mk760e5b/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Floctek%2Fe8-ja%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Floctek%2Fi%2F10000314%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- 電動昇降デスク FlexiSpot E7 昇降デスク 電動 オフィスデスク セット パソコンデス…（FlexiSpot楽天市場店）: https://hb.afl.rakuten.co.jp/hgc/g00t68zo.mk75zb7f.g00t68zo.mk760e5b/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Floctek%2Fe7-pr1407-all%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Floctek%2Fi%2F10000339%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- メーカー在庫品 Steelcase ジェスチャー APモデル ウレタンキャスター(カーペット・堅…（WORKAHOLIC store）: https://hb.afl.rakuten.co.jp/hgc/g00q0kco.mk75zde3.g00q0kco.mk76035a/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Fof9%2Fgesture-chair-001%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Fof9%2Fi%2F10007992%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- ハーマンミラー アーロンチェア リマスタード Bサイズ グラファイト/ポリッシュドベース ポスチ…（アーロンチェア by THE CHAIR SHOP）: https://hb.afl.rakuten.co.jp/hgc/g00rynoo.mk75z586.g00rynoo.mk7605a0/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Fchairshop%2Fremastered_aeron_chair_cd_g1%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Fchairshop%2Fi%2F10000393%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- メーカー在庫品 Steelcase リープV2 APモデル ウレタンキャスター(カーペット・堅床…（WORKAHOLIC store）: https://hb.afl.rakuten.co.jp/hgc/g00q0kco.mk75zde3.g00q0kco.mk76035a/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Fof9%2Fleap-chair-001%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Fof9%2Fi%2F10007991%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- NuPhy｜ニューフィ キーボード Air75 V2(Cowberry・英語配列) ブラック b…（楽天ビック(ビックカメラ×楽天)）: https://hb.afl.rakuten.co.jp/hgc/g00r7ldo.mk75z9e1.g00r7ldo.mk760ab0/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Fbiccamera%2F4570001393884%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Fbiccamera%2Fi%2F14489545%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- NuPhy｜ニューフィ キーボード Air75 V2(Moss・英語配列) ブラック ba75v…（楽天ビック(ビックカメラ×楽天)）: https://hb.afl.rakuten.co.jp/hgc/g00r7ldo.mk75z9e1.g00r7ldo.mk760ab0/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Fbiccamera%2F4570001393891%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Fbiccamera%2Fi%2F14489550%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- BenQ｜ベンキュー USB-C接続 PCモニター Mac向けシリーズ MA270U-JP [2…（楽天ビック(ビックカメラ×楽天)）: https://hb.afl.rakuten.co.jp/hgc/g00r7ldo.mk75z9e1.g00r7ldo.mk760ab0/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Fbiccamera%2F4544438016777%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Fbiccamera%2Fi%2F14937576%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- ロジクール ワイヤレスマウス トラックボール MX ERGO S 無線 静音 Bluetooth…（ロジクール 公式ストア）: https://hb.afl.rakuten.co.jp/hgc/g00tpxdo.mk75zc26.g00tpxdo.mk760c5f/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Flogicool%2Fmxtb2%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Flogicool%2Fi%2F10000683%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- ロジクール ワイヤレス キーボード KX700 MX KEYS mini 充電式 bluetoo…（ロジクール 公式ストア）: https://hb.afl.rakuten.co.jp/hgc/g00tpxdo.mk75zc26.g00tpxdo.mk760c5f/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Flogicool%2Fkx700gr%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Flogicool%2Fi%2F10000432%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- ロジクール ワイヤレス キーボード MX KEYS mini for Mac KX700 US配…（ロジクール 公式ストア）: https://hb.afl.rakuten.co.jp/hgc/g00tpxdo.mk75zc26.g00tpxdo.mk760c5f/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Flogicool%2Fkx700mpg%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Flogicool%2Fi%2F10000468%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- SONY｜ソニー ブルートゥースヘッドホン プラチナシルバー WH-1000XM5SM [オーバ…（楽天ビック(ビックカメラ×楽天)）: https://hb.afl.rakuten.co.jp/hgc/g00r7ldo.mk75z9e1.g00r7ldo.mk760ab0/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Fbiccamera%2F4548736132573%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Fbiccamera%2Fi%2F13768906%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- SONY｜ソニー ブルートゥースヘッドホン ブラック WH-1000XM5BM [オーバーヘッド…（楽天ビック(ビックカメラ×楽天)）: https://hb.afl.rakuten.co.jp/hgc/g00r7ldo.mk75z9e1.g00r7ldo.mk760ab0/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Fbiccamera%2F4548736132566%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Fbiccamera%2Fi%2F13768907%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- SONY｜ソニー ブルートゥースヘッドホン スモーキーピンク WH-1000XM5 PM [オー…（楽天ビック(ビックカメラ×楽天)）: https://hb.afl.rakuten.co.jp/hgc/g00r7ldo.mk75z9e1.g00r7ldo.mk760ab0/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Fbiccamera%2F4548736163560%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Fbiccamera%2Fi%2F14933236%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- 1000円OFF PCモニタースタンド 収納ラック 木製 pcデスク 天然木材 ウォールナット…（KOTO COCHI）: https://hb.afl.rakuten.co.jp/hgc/g00tu6jo.mk75zfd7.g00tu6jo.mk7609ba/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Ffah1%2Fj7n5-ash-tzbygt%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Ffah1%2Fi%2F10006678%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- 1000円OFF PCモニタースタンド 収納ラック 木製 pcデスク 天然木材 ウォールナット…（KOTO COCHI）: https://hb.afl.rakuten.co.jp/hgc/g00tu6jo.mk75zfd7.g00tu6jo.mk7609ba/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Ffah1%2Fj7n5-ash-tzbyg%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Ffah1%2Fi%2F10016233%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f
- 1000円OFF PCモニタースタンド 収納ラック 木製 pcデスク 天然木材 ウォールナット…（useful-store楽天市場店）: https://hb.afl.rakuten.co.jp/hgc/g00u0mgo.mk75z33c.g00u0mgo.mk76010c/?pc=https%3A%2F%2Fitem.rakuten.co.jp%2Fuseful-store%2Fjpil-qx4i-js56o%2F&m=http%3A%2F%2Fm.rakuten.co.jp%2Fuseful-store%2Fi%2F10008447%2F&rafcid=wsc_i_is_34825c78-eb41-4b7d-a0cf-10466126f41f

---
この原稿は data/price_site/build_price_db.py が 2026-11-29 までの価格記録から自動で作りました。文章の生成に外部の AI や有料の API は使っていません。
