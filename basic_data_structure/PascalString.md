# パスカル文字列（Pascal strings）
Pascal言語であつかわれる文字列の形式。長さの上限は255バイト。

Photoshopファイル中では、パスカル文字列のデータ長が2または4の倍数ではない場合データ長を揃えるために0でパディングして利用される事が多い。

## データ構造
| データ型 | データ長 | 内容 |
|---------|----:|-----|
| uint8 | 1 | 文字数 |
||| 以下のデータが文字数分繰り返される |
| uint8 | 1 | ACSIIコード |
 
## 例: PSD
| 文字数 = 3 | P | S | D |
|--------|---|---|---|
| 0x03 | 0x50 | 0x53 | 0x44 |

## 参考

* [C文字列とPascal文字列](http://www.jirokichi.jp/products/download/JSDN/references/CstrAndPstr.htm)