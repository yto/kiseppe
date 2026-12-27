# キセッペ - Kiseppe

Browser (Chrome/Firefox) Extension : Price Hitory Graph for Japanese Amazon Kindle Books

<img src="https://www.listasin.net/api/img/chex-kiseppe-1280x800.jpg" width="640" height="400">

## 概要

キセッペ (Kiseppe) は、
Kindle セール情報サイト「キンセリ」のブラウザ拡張機能です。

日本のアマゾン (amazon.co.jp) の Kindle 書籍ページに価格推移グラフを直接表示します。
セール対象作品の場合はセールまとめページへのリンクも表示します。
また、Kindle 本の検索結果ページ、著者ページ、ランキングページなどに割引情報を表示します。

Kiseppe directly displays a price trend chart on Kindle book pages of Amazon Japan (amazon.co.jp).
If the book is on sale, a link to the sale summary is provided.
Additionally, it displays discount information on Kindle search results, author pages, ranking pages, and similar pages.

詳しくは[キセッペの公式ページ](https://yapi.ta2o.net/kndlsl/kiseppe/)をご覧ください。

## リンク

- [Kiseppe - Price Chart for Amazon Japan Kindle - Chrome ウェブストア](https://chrome.google.com/webstore/detail/kiseppe-price-chart-for-a/jhmbgbjpbiiklgmfabbcldoddlljplle)
  - Chrome 拡張機能のブラウザ公式の入手先
- [Kiseppe - Kindle Price Chart – 🦊 Firefox (ja) 向け拡張機能を入手](https://addons.mozilla.org/ja/firefox/addon/kiseppe-price-chart-kindle/)
  - Firefox 拡張機能のブラウザ公式の入手先
- [キセッペ (キンセリのブラウザ拡張機能)](https://yapi.ta2o.net/kndlsl/kiseppe/)
  - キセッペの公式ページです
- [キンセリ](https://yapi.ta2o.net/kndlsl)
  - Kindle セール情報サイト
  - キセッペではキンセリで整備しているデータを利用しています
  
## ライセンスと API の利用について

このリポジトリのコードは MIT ライセンスで公開しています（[LICENSE](LICENSE)）。
コードの改造や再配布は、MIT ライセンスの範囲で自由に行えます。

ただし、キセッペが呼び出しているキンセリの API（`https://www.listasin.net/api/` 以下）と、そこから返すデータは、MIT ライセンスの対象に含みません。
この API は、キセッペ本体（Chrome ウェブストアと Firefox Add-ons で配布しているもの）とキンセリのサイトから使うためのものです。
改造した拡張機能、ほかのアプリやスクリプトから API を呼び出すことは認めていません。
Amazon の API から得たデータを再配信しているとみなされるおそれがあるためです。
キセッペ本体以外からの呼び出しは、予告なく止めることがあります。

改造して使う場合は、API を呼び出す部分を取り除くか、ご自身で用意したデータに差し替えてください。

The source code in this repository is released under the MIT License.
However, the Kinseli API (`https://www.listasin.net/api/`) called by Kiseppe, and the data it returns, are not covered by the MIT License.
The API is provided only for the official Kiseppe extension (distributed via the Chrome Web Store and Firefox Add-ons) and the Kinseli website.
Calling the API from modified extensions, other apps, or scripts is not permitted, and such access may be blocked without notice.

## 作者

[yto](https://x.com/yto)

キンセリの開発・運営を行っています




