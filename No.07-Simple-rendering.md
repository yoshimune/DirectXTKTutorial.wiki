this page refers to [DirectXTK/Simple rendering](https://github.com/Microsoft/DirectXTK/wiki/Simple-rendering)

# Background
Direct3D11の描画指令を出すために、以下の設定を行う必要があります。

* 頂点の描画要素を含んだ_vertex buffer_
* _vertex buffer_内の頂点情報をメモリ上にレイアウトする_input layout_
  * 参考：[describes](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476180.aspx)
* _primitive_
