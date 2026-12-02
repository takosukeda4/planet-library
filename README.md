# planet-library

VRChat ワールド「Just プラネタリウム」の書庫で読む本の、配信用のリポジトリです（GitHub Pages）。ワールドの中から VRCStringDownloader で読み込むための形にしてあります。ブラウザで読むときは、元の [青空文庫さん](https://www.aozora.gr.jp/) をご覧ください。

This repository hosts Japanese public-domain books for the in-world library of the VRChat world "Just Planetarium", served via GitHub Pages. The texts come from [Aozora Bunko](https://www.aozora.gr.jp/). To read them in a browser, please visit Aozora Bunko.

## 出典

- 本文: [青空文庫さん](https://www.aozora.gr.jp/) の、著作権の保護期間が終わった作品 17,342 作品。青空文庫さんの一覧で、作品と著者・訳者ほか全員の著作権フラグが「なし」になっている物だけを使っています（日本の法律での扱いです。国によっては保護期間が残っている作品があります）。
- 本文のファイル: 2023 年 3 月までの作品は [aozorahack さんのミラー](https://github.com/aozorahack/aozorabunko_text)、それより新しい作品は青空文庫さんの公開ファイル。
- 取り扱いは [青空文庫収録ファイルの取り扱い規準](https://www.aozora.gr.jp/guide/kijyunn.html) によります。
- `v1/index.txt` は、青空文庫さんの「公開中 作家別作品一覧拡充版」（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)）を加工して作りました。並べる順には青空文庫さんのアクセスランキング（2022 年）を使っています。

作品名・著者・訳者・底本・入力者・校正者・作成日などは、作品ごとに奥付として全部残し、ワールドの中では最後のページに出しています。入力・校正ほか、本を届けてくださっているみなさまに感謝いたします。

## 変えたところ（2026 年 12 月）

青空文庫さんのファイル（Shift_JIS・注記形式）から、プログラムで次のように変換しました。文章は書き換えていません。

- 文字コードを UTF-8 にしました。
- ルビと傍点は、本文から分けて位置の表にしました。
- 外字の注記とアクセント分解は、Unicode の文字にしました。Unicode にない字と、ワールドのフォントにない字（全体の約 0.003%）は「〓」にしました。
- 字下げ・見出し・地付き・改ページの注記は、レイアウトの印にしました。
- 文字の大きさ・太字・斜体・横組み・図版・返り点・「底本では」などの注記は省きました。
- 長い作品は、いくつかの部に分けました。

正確な本文が要るときは、青空文庫さんのファイルか底本をご確認ください。変換の誤りは青空文庫さんではなく、このリポジトリの責任です。

## ファイル

- `v1/index.txt` : 作品の一覧（UTF-8、1 行 1 作品、欄の区切りは U+001F）
- `v1/p/0000.txt` … : 本文のまとまり（作品の区切りは U+001D、欄の区切りは U+001F）。どの作品がどこにあるかは `index.txt` に書いてあります。
