## DirectXMath の精度が低いかもしれない問題

### 解消できない誤差

BVHの最初のフレームは直立姿勢ですが、なぜか背中が徐々に曲がったり、おじぎで足がくっついたりします。

![wrong](DXMathAccuracy_wrong.png)

左右の足が重なってしまいました。

![wrong2](DXMathAccuracy_wrong2.png)

直立姿勢ですが、背中が左のほうに曲がっているのがわかるでしょうか。

rev b7997721e8a369bc92042a83e39d13ffbca46702


### DirectXMathを使わないでみた

計算誤差が発生しているのではと疑い、DirectXMathのいくつかの関数を自作の関数に置き換えてみます。

![fixed](DXMathAccuracy_fixed.png)
![fixed2](DXMathAccuracy_fixed2.png)

XMQuaternionRotationMatrix（又はQuaternion::CreateFromRotationMatrix）を自作のものに変えたところで改善しました。

rev 6fd833a068c39d08d97dc53b292e6ff20e7b6d73