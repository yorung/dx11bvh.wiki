## DirectXの行列でBVHをつかう時の注意点

BVHのフォーマットは階層構造を成しており、各階層は更に位置（OFFSET/Xposition/Yposition/Zposition)と回転（Xrotation/Yrotation/Zrotation)の各要素に分かれます。

重要なのは掛ける順番で、例えば以下のような行が親から孫まで３階層にわたって続いたとします。

OFFSET x x x

CHANNELS 3 Yrotation Xrotation Zrotation


登場する要素の順番はそのまま掛ける順番となります。

親のワールド行列計算方法

O1 x Y1 x X1 x Z1

子のワールド行列計算方法

O1 x Y1 x X1 x Z1 x O2 x Y2 x X2 x Z2

孫のワールド行列計算方法（BVHでは最下層の回転は定義されません）

O1 x Y1 x X1 x Z1 x O2 x Y2 x X2 x Z2 x O3

  
ところが、上の行列式はOpenGLなどでよく使われる方式で、左がマクロ（ワールド座標系のほう）、右がミクロ（より階層の深い方、頂点など）となります。

DirectXでよく使われる方法は逆で、左がミクロで右がマクロです。というわけで、全部逆方向に掛けなければいけません。

親のワールド行列計算方法

Z1 x X1 x Y1 x O1

子のワールド行列計算方法

Z2 x X2 x Y2 x O2 x Z1 x X1 x Y1 x O1

孫のワールド行列計算方法

O3 x Z2 x X2 x Y2 x O2 x Z1 x X1 x Y1 x O1
