## DirectXMath の精度かと悩まされたバグ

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

### 疑問

標準で提供されているものがそんなに精度が悪いだろうかという疑問が湧きます。
しかし、"DirectXMath 精度" "Directxmath accuracy"で検索しても、特に何もみつかりません。

DirectXMathはSSEを使っています。もしかしてSSEの問題ではないかと思いました。SSE_XM_NO_INTRINSICS_ マクロを定義することでSSEを無効にしてコンパイルできます。やってみました。なぜかSpriteBatchでリンクエラーがでるので、関連コードを削除してリンクしてみます。

結局SSEは関係ないようでしたが、SSEを切ることでBVH側のアニメーションが壊れて出てきました。

### 解決

結論からいうと、XMQuaternionRotationMatrix にスケーリングが入った行列を渡していて、結果が未定義になっていました。Tiny.xのアニメーションには回転だけではなく微妙なスケーリングが入っています。スケーリングを除去してXMQuaternionRotationMatrixを実行することで正しい結果が得られました。

http://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.quaternion.xmquaternionrotationmatrix(v=vs.85).aspx

リファレンスに書いてありますね。

SSEを切った場合明らかに壊れた結果が出力されましたが、SSEをONにしていると一見正しいような結果が得られていて、原因の究明に時間が掛かりました。