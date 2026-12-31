# 共通テスト

ブラウザの開発でも使われる [web-platform-tests](https://github.com/web-platform-tests/wpt)（WPT）のうち、HTML パーサーのテストを流します。

## 実行する

リポジトリの一番上のフォルダで実行します。

```bash
blood run html_parser.conformance.wpt.main
```

ファイルごとの結果と、一致しなかったテストの「期待する木」と「実際の木」が出ます。

`blood test` でも同じテストを流します。1件でも落ちると失敗します。

## 確かめていること

- できた木が一致するか。
- エラーのあるページで、エラーを1つ以上報告するか。仕様が求めているのはここまでで、数え方はファイルごとに違うため、数は比べていません。
- JavaScript が有効なブラウザの読み方と、無効なブラウザの読み方の両方。`<noscript>` の中身が変わります。どちらかだけと書かれていないテストは、両方で流すので2件と数えます。
- `scripted_*.dat` の6件は流しません。ページの中の JavaScript を実際に動かすテストで、このパーサーには動かす機能がないためです。

## テストデータ

`data/*.dat` は、WPT のコミット `542a238f92a317d1c6bb0e4a172f8d75904b3435` の `html/syntax/parsing/resources/` をそのまま写したものです。ライセンスは `data/LICENSE.md`（3-Clause BSD）です。

更新するときは、ファイルを差し替えてから、上のコミットと `wpt_tests.blood` の件数を直します。
