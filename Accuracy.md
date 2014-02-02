## 計算誤差が発生するバグ

### 解消できない誤差

BVHの最初のフレームは直立姿勢ですが、なぜか背中が徐々に曲がったり、おじぎで足がくっついたりします。

![wrong](DXMathAccuracy_wrong.png)

左右の足が重なってしまいました。

![wrong2](DXMathAccuracy_wrong2.png)

直立姿勢ですが、背中が左のほうに曲がっているのがわかるでしょうか。

rev b7997721e8a369bc92042a83e39d13ffbca46702

結論からいうと、XMQuaternionRotationMatrix にスケーリングが入った行列を渡していました。リファレンスにもありますが、スケーリングが入っていると結果が未定義になります。

http://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.quaternion.xmquaternionrotationmatrix(v=vs.85).aspx

Tiny.xのアニメーションには回転だけではなく微妙なスケーリングが入っています。スケーリングを除去してXMQuaternionRotationMatrixを実行することで正しい結果が得られました。

### Tiny.xの各ボーンが直交行列になっていないらしい？

ちゃんと踊るようになりました。しかし、BVHの踊りとは微妙に手足の角度が違うように見えます。

[グラム・シュミットの正規直交化法](http://ja.wikipedia.org/wiki/%E3%82%B0%E3%83%A9%E3%83%A0%E3%83%BB%E3%82%B7%E3%83%A5%E3%83%9F%E3%83%83%E3%83%88%E3%81%AE%E6%AD%A3%E8%A6%8F%E7%9B%B4%E4%BA%A4%E5%8C%96%E6%B3%95)を適用してみます。
やや改善したように見えますが…

### DirectXMathを使わないでみた

DirectXMathかfloatの精度による計算誤差が発生しているのではと疑い、DirectXMathのいくつかの関数を自作の関数に置き換えてみます。

![fixed](DXMathAccuracy_fixed.png)
![fixed2](DXMathAccuracy_fixed2.png)

XMQuaternionRotationMatrix（又はQuaternion::CreateFromRotationMatrix）を自作のものに変えたところで改善しました。

rev 6fd833a068c39d08d97dc53b292e6ff20e7b6d73

標準で提供されているものがそんなに精度が悪いだろうかという疑問が湧きます。
しかし、"DirectXMath 精度" "Directxmath accuracy"で検索しても、特に何もみつかりません。

DirectXMathはSSEを使っています。もしかしてSSEの問題ではないかと思いました。SSE_XM_NO_INTRINSICS_ マクロを定義することでSSEを無効にしてコンパイルできます。やってみました。なぜかSpriteBatchでリンクエラーがでるので、関連コードを削除してリンクしてみます。

結局SSEは関係ないようでしたが、SSEを切ることでBVH側のアニメーションが壊れて出てきました。

SSEを切った場合明らかに壊れた結果が出力されましたが、SSEをONにしていると一見正しいような結果が得られていて、原因の究明に時間が掛かりました。