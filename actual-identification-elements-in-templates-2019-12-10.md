なんでもデコードするDBを作るとすると、観測プラットフォームを識別する一般名前空間の広さを知っておかねばならない。

# 通数調査

bufrdump.rb -f obsbf-2019-12-10.tar を sort して分類してみた。

|識別に使える要素|通数|意味|
|:-------------|----|----|
|001001,001002,001015|10155|国際地点番号（名前あり）|
|001001,001002|15102|国際地点番号|
|001101,001102|21|各国固有番号の地点|
|001006|11005|フライトナンバー（あまり良くはないがしょうがない）|
|001008|2581|機体番号|
|001010|0|ブイ|
|001011|1426|船舶|

雑感

- 記述子があるというだけで欠損しているかはチェックしていない。SYNOP MOBIL の場合は欠損しているのだろう。
- 衛星には手をだしていないが、SAREP の場合 001007 衛星番号を使うのか、（複数現れて困るけど）台風名 001027 を使うのか。まあ衛星番号にせざるを得ないのだろう。
- WIGOS 地点番号は使われていない。

# ビット数の検討

|記述子|意味|ビット幅|型|
|:----|----|:------|--|
|001001|WMO block number|7|整数|
|001002|WMO station number|10|整数|
|001006|Aircraft flight number|64 = 8x8|文字列|
|001007|Satellite identifier|10|符号表|
|001008|Aircraft registration number or other identification|64 = 8x8|文字列|
|001010|Stationary buoy platform identifier|64 = 8x8|文字列|
|001011|Ship or mobile land station idenfier|72 = 9x8|文字列|
|001101|State identifier|10|符号表|
|001102|National station number|30|整数|
|00125|WIGOS identifier series|4|整数|
|00126|WIGOS issuer of identifier|16|整数|
|00127|WIGOS issue number|16|整数|
|00128|WIGOS local identifier|128 = 16x8|文字列|

