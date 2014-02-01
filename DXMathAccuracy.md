## DirectXMath の精度が低いかもしれない問題

BVHの最初のフレームは直立姿勢ですが、なぜか背中が徐々に曲がったり、おじぎで足がくっついたりします。
![b](a)
![wrong](DXMathAccuracy_wrong.png)
![wrong2](DXMathAccuracy_wrong2.png)

[[DXMathAccuracyFixed.png]]

rev b7997721e8a369bc92042a83e39d13ffbca46702


計算誤差が発生しているのではと疑い、DirectXMathのいくつかの関数を自作の関数に置き換えたところ改善しました。

![DXMathAccuracy_fixed.png]
![DXMathAccuracy_fixed2.png]
rev 8108b7c8b2ccc2b4f4c8484f5d91aeff2167cc68