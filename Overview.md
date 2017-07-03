# PSDファイル構造についてのイントロダクション

PSDファイルはこんな構造をしてます。ちなみにビッグエンディアンです。

![photoshop-file-structure](../wiki/images/overview/overview-fig1.png)


なんか色々とありますが、最低限必要なのは先頭の「**ファイルヘッダー**」ブロックと最後尾の「**イメージデーター**」ブロックだけ。

ヘッダーをつくってイメージデータを書き込めば、画像のみ（レイヤー無し）のPSDファイルがいっちょあがりです。

ただし、「イメージデータ」ブロックではアルファチャンネルが使えないようなので、背景が透過しているPNGファイルをそのまま変換するには「レイヤー及びマスク情報」ブロックを使わないといけないようです。



## ファイルヘッダーの構造

**ファイルヘッダー**はこんな構造をしている26byte固定のデータです。

![header](../wiki/images/overview/overview-fig2.png)


## イメージデータブロック以外のブロック

**ファイルヘッダー**と**イメージデータ**以外のブロックは、各々先頭で自身のブロックサイズを指定してあげる必要があります。ブロックの中身がない場合は`0`を指定します。

![other-block](../wiki/images/overview/overview-fig3.png)


## イメージデータブロック

**イメージデータブロック**は背景画像に該当する画像データを扱うためのブロックで、下記のような構造になってます。

![image-data](../wiki/images/overview/overview-fig4.png)



## 実際のPSDデータの例

ちなみに、2x2の合計4pixelで構成されたPSDデータは下記のようになります。

![concat](../wiki/images/overview/overview-fig5.png)

## 参照
* [Adobe Photoshop File Formats Specification](http://www.adobe.com/devnet-apps/photoshop/fileformatashtml/)

以上。