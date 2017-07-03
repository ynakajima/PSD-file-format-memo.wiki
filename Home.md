# PSDファイルフォーマットメモ

> Adobe Photoshop の PSD | PSB ファイルフォーマットについてのメモ

## オーバービュー
[[PSDファイル構造についてのオーバービュー|Overview]]：ざっと理解したい人向けの図説付きイントロダクション

## ファイル形式について

### バイナリデータの格納順
バイナリデータの格納順はビッグエンディアン。

### ビッグドキュメント形式（PSB）
30万画素以上を扱う場合は PSB ファイル形式になる。


## PSD / PSB ファイルの基本構造
Photoshopファイルフォーマットは次にしめす５つの主要なセクションによって成り立っている。

| byte長 | セクション名 | 概要 |
|--------|------------|----|
| 26byte | [[ファイルヘッダ|FileHeader]] | PSDファイルの基本情報 |
| 可変長  | [[カラーモードデータ|ColorModeData]] | インデックスカラーとデュオトーン用の色データ |
| 可変長  | [[イメージリソース|ImageResource]] | パスデータ等の非ピクセルデータを格納 |
| 可変長  | [[レイヤー及びマスク情報|LayerAndMaskInformation]] | レイヤーとマスクデータ |
| 可変長  | [[イメージデータ|ImageData]] | 全レイヤーとマスクが統合されたイメージデータ |

ファイルヘッダは26byteの固定長であり、他の４つのセクションは可変長である。

ファイルヘッダー以外の各セクションは、その最初のフィールドにセクションのバイト数を示す「バイト長（Length）」フィールドを持つ。

各セクションの詳細な情報については、上記リストのリンク先を参照のこと。

## 各セクションで共通に使用される主要なデータ構造
Photoshopファイルフォーマットの各セクション内で共通に使用される主なデータ構造を下記に示す。詳細は各々のリンク先を参照。

* [[ユニコード文字列（Unicode String）|UnicodeString]]：ユニコードの文字列を表現するデータ構造。
* [[パスカル文字列（Pascal String）|PascalString]]：Pascal言語であつかわれる文字列の形式。
* [[ディスクリプタ（Descriptor）|Descriptor]]：Photoshopファイルフォーマット中で汎用的に使用されるデータ形式。リスト、整数、浮動小数点数、文字列、列挙型、真偽値、参照、生データなどの各種データを柔軟に取り扱うことができる。
* [[カラーデータ（Color）|ColorData]]：Photoshopファイルフォーマット中で利用されるカラーデータ構造。色空間情報と実際のカラーデータから成り立つ。

## 参考資料
* [Adobe Photoshop File Formats Specification](http://www.adobe.com/devnet-apps/photoshop/fileformatashtml/): Adobeの公式な仕様書
* [フォトショップ用語 英語-日本語対応表](http://memopad.bitter.jp/w3c/home/Photoshop/terms/photoshopTerms.html)
* [Anatomy of a PSD File](https://github.com/layervault/psd.rb/wiki/Anatomy-of-a-PSD-File)
