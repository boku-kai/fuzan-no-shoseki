# 傅山の書跡

傅山　明・清（中国）

この作品の、パブリックドメインの画像を集めたものです。書のお手本として見たり、臨書や研究に使ったりできます。

## 画像

| ファイル | 説明 | 作者・所蔵 | 権利 | 出典 |
|---|---|---|---|---|
| [images/01.jpg](images/01.jpg) | Calligraphy of Fu Shan | Unknown authorUnknown author | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Calligraphy_of_Fu_Shan.png) |
| [images/02.jpg](images/02.jpg) |  | https://digicol.dpm.org.cn/cultural/detail?id=eab4f9517c0c4b63946a34bda4a915c6 | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%E5%82%85%E5%B1%B1%E8%8D%89%E4%B9%A6%E4%B8%B4%E5%B8%96%E8%BD%B4.png) |

- `images/` は元の画像の解像度のままです。台・色見本・定規の写った撮影は作品の部分を切り抜き、meta.json の rect に元の画像のどこかを書いています。`thumbs/` は幅 500px のサムネイルです。

## 法帖・書跡の面 (books/)

所蔵館の公開した画像 (PDF・写真) の面から、作品の部分を切り抜いて向きを立てたものです。meta.json の rect は元の面 (原寸) のどこを切り抜いたか、rotate は切り抜いたあとに回した向き (時計回りの度数) です。

| フォルダ | 本 | 面数 | 出典・権利 |
|---|---|---|---|
| [books/cm-w052/](books/cm-w052/) | 傅山の書跡 (Wikimedia Commons) | 1 | [Wikimedia Commons 「傅山草书临帖轴.png」 / Public domain](https://commons.wikimedia.org/wiki/File:%E5%82%85%E5%B1%B1%E8%8D%89%E4%B9%A6%E4%B8%B4%E5%B8%96%E8%BD%B4.png) |

- `books/<名前>/images/` は元の面の原寸から切り抜いたもの (縮めていません)、`thumbs/` は幅 500px のサムネイルです。

## 書誌 (catalog.json)

作品の題・読み・別名 (aliases: 表記ゆれや通称。墨海の作品検索はこれでも探せます)・書家と書家の読み・書体・時代・国と、伝本や拓本の公開されているページへのリンク (witnesses) です。墨海の作品ページは、ここから書誌情報を出しています。誤りがあれば issue か pull request で知らせてください。

## 書き下しと現代語訳 (kundoku.json)

本文を段落ごとに分け、原文 (gen)・書き下し (kaki)・現代語訳 (yaku) を並べたものです。墨海で書いたもので、CC0 1.0 です。状態は「下校正済み」です。誤りがあれば issue で知らせてください。

- `meta.json` に、画像ごとの出典・作者・権利・元の画像の URL をまとめています。

## 権利

画像は、出典のページでパブリックドメイン (または CC0) とされているものだけです。
このリポジトリは [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.ja) です (LICENSE)。
使うときに「墨海」と、画像の所蔵先・出典を書いていただけると助かります。

## 誤りを見つけたら

別の作品の画像が入っている、字の読みや枠がずれている、権利の表示が違う、などに気づいたら、issue で知らせてください。

ほかの作品の画像は [github.com/boku-kai](https://github.com/boku-kai) にあります。
