ちょっとベンチマークをしておく。

# その１：bufr2synop

* プログラム： bufr2synop -o/dev/null
* 入力：BABJ発BUFR (SYNOP, TEMP, PILOT)
* CPU: Xeon E5-2640 2.40GHz (4799.99 bogomips)
* 占有しているわけではない

# 現行HEAD c94be48

|回数|real|user|sys|
|----|----|----|----|
|#1|2.182|2.139|0.021|
|#2|2.171|2.123|0.019|
|#3|2.074|2.019|0.024|

