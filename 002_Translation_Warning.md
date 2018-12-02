### quastion
以下のワーニングが出たが原因と結果にどう影響するか分からない
[1] 18:41:59 Translation WarningAssuming fixed start value for the following 1 variables:         x:VARIABLE(start = 0.0 unit = "m" )  "position" type: Real 

### Answer
初期値で以下の値を入れたという意味
変数の宣言で以下のようにすると出力される
x(start=0)

initial equationでstart値を定義すれば出てこなくなる