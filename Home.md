# Game of Life

## View.hs
ゲームの盤面とかを描画したりします．

### cell :: (Float, Float, Color) -> Picture
セルを作ります．出力は四角です．

セルは，はじめのタプルに座標と色を入れて渡します．`(x, y, color)`のようにします．

座標は，左上を`(0, 0)`として，縦軸を`y`，横軸を`x`として増加していきます．大きさは，`fiieldWidth`によって定まります．

### render :: Field -> Picture
`Field`，すなわち`Color`の二重リストを渡すと適切に`cell`を大量に呼んで，フィールドの`Picture`を作成します．

`simulate`などに渡せば，そのまま描画用の関数となります．

この際，`background`によって，格子も作成します．