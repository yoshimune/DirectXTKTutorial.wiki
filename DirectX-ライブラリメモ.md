# DirectX

## DirectX::CommonStates
**CommonStates**クラスはDirect3Dレンダリングステートを最も一般的な組み合わせで簡単に設定できるファクトリです。

https://github.com/Microsoft/DirectXTK/wiki/CommonStates

## DirectX::BasicEffect
**BasicEffect**はXNA Game Studio4(`Microsoft.Xna.Framework.Graphics.BasicEffect`)からの組み込みBasicEffectのネイティブ実装です。テクスチャマッピング・vertexカラー・ディレクショナルVertexライティング・ディレクショナルpixelライティング・フォグをサポートします。

https://github.com/Microsoft/DirectXTK/wiki/BasicEffect

## DirectX::PrimitiveBatch<T>
**DirectX::PrimitiveBatch**はDirect3Dでのラインや三角形といった動的に生成されたジオメトリを簡単で効果的に描画するヘルパーです。これは従来のDirect3D 9 APIの`DrawPrimitiveUP`と`DrawIndexedPrimitiveUP`と同じ役割をします。動的サブミッションはプロシージャルなジオメトリを描画するとても効果的なパターンです。そしてデバッグレンダリングが簡単にできます。しかし、フレームごとに変化しないVBsとIBsを使う従来の静的バッファほど効率的ではありません。過度の動的サブミッションはアプリケーションのパフォーマンスを恒常的に低下させる原因となります。したがって、本当に毎フレームトポロジーを再生成するような柔軟性が必要でないかぎり、[Model](https://github.com/Microsoft/DirectXTK/wiki/Model)・[GeometricPrimirive](https://github.com/Microsoft/DirectXTK/wiki/GeometricPrimitive)か自前のVB/IBによるプリミティブバッチを使うことを検討すべきです。

PrimitiveBatchはvertexとindexのバッファを管理します。その際、_DISCARD_と_NO_OVERWRITE_を参考にGPUパイプラインが失速することを回避します。隣接する描画リクエストを自動で管理し、もしDrawLineを行ごとに100回呼び出した場合、一つのドローコールにまとめてコールします。

PrimitiveBatchは最終的なドローコールをする際のvertexバッファ・indexバッファ・プリミティブトポロジーの設定に責任を持っています。よりハイレベルな[SpriteBatch](https://github.com/Microsoft/DirectXTK/wiki/SpriteBatch)ヘルパーとは異なり、シェーダー・レイアウトのインプット・その他のオブジェクトの設定は提供しません。PrimitiveBatchは大抵[BasicEffect](https://github.com/Microsoft/DirectXTK/wiki/Effects)と[VertexTypes](https://github.com/Microsoft/DirectXTK/wiki/VertexTypes)からの構造体と合わせて使用されます。しかし、それ以外のシェーダーやvertexフォーマットとも連携することができます。

https://github.com/Microsoft/DirectXTK/wiki/PrimitiveBatch


## DirectX::VertexPositionColor
**DirectX::VertexPositionColor**は**VertexTypes.h**から提供される構造体の一つです。

https://github.com/Microsoft/DirectXTK/wiki/VertexTypes

# d3d11.h

## ID3D11InputLayout
入力アセンブラーステージの入力データにアクセスします。

https://msdn.microsoft.com/ja-jp/library/ee419857(v=vs.85).aspx


## ID3D11Device
デバイスインターフェイスです。デバイスインターフェイスは仮想アダプタを表します。これはリソースを作成するために使用されます。(デバイスについては[こちら](https://msdn.microsoft.com/ja-jp/library/ee422090(v=vs.85).aspx))  

https://docs.microsoft.com/ja-jp/windows/desktop/api/d3d11/nn-d3d11-id3d11device

## ID3D11Device1
`ID3D11Device`にいくつかの関数を追加したものです。

https://docs.microsoft.com/en-us/windows/desktop/api/d3d11_1/nn-d3d11_1-id3d11device1


## ID3D11Device::CreateInputLayout

入力アセンブラステージで使用される入力バッファデータを記述するための入力レイアウトオブジェクトを作成します。  
（入力アセンブラステージに関しては[この辺](https://msdn.microsoft.com/ja-jp/library/hh873194.aspx)を参照）

作成した入力レイアウトオブジェクトは描画APIを呼び出す前に入力アセンブラステージにバインドする必要があります。  
シェーダー[シグネチャ](http://e-words.jp/w/%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3.html)から入力レイアウト、オブジェクトが作成されると、同じ入力シグネチャ（セマンティクス含む）を持つ他のシェーダーでこの入力レイアウトオブジェクトを再使用できます。これにより同じ入力を持つ多数のシェーダーを使用する場合に、入力レイアウトオブジェクトの作成が簡素化されます。


```cpp
HRESULT CreateInputLayout(
  const D3D11_INPUT_ELEMENT_DESC *pInputElementDescs,
  UINT NumElements,
  const void *pShaderBytecodeWithInputSignature,
  SIZE_T BytecodeLength,
  ID3D11InputLayout **ppInputLayout
);
```

https://msdn.microsoft.com/ja-jp/library/ee419795(v=vs.85).aspx


## ID3D11DeviceContext::OMSetBlendState

出力結合ステージのブレンディングステートを設定します。  
引数を見たほうがわかりやすいかもしれません。

```cpp
void OMSetBlendState(
  ID3D11BlendState *pBlendState,
  const FLOAT BlendFactor[4],
  UINT SampleMask
);
```

* _pBlendState_
  * ブレンディングステートインターフェースへのポインタです。
  * DXTだと`CommonStates->Opaque()`とかを設定します
  * [ID3D11BlendState](https://msdn.microsoft.com/ja-jp/library/ee419530(v=vs.85).aspx)参照
* _BlendFactor_
  * ブレンディング配列
  * [D3D11_BLEND_BLEND_FACTOR](https://msdn.microsoft.com/ja-jp/library/ee416042(v=vs.85).aspx)参照
* _SampleMask_
  * 32ビットサンプルカバレッジ
  * 既定値は _0xffffffff_

https://msdn.microsoft.com/ja-jp/library/ee419702(v=vs.85).aspx

## ID3D11DeviceContext::OMSetDepthStencilState

出力結合ステージの震度ステンシルステートを設定します。

https://msdn.microsoft.com/ja-jp/library/ee419704(v=vs.85).aspx

## ID3D11DeviceContext::RSSetState

パイプラインラスタライザーステージのラスタライザステートを設定します。

https://msdn.microsoft.com/ja-jp/library/ee419742(v=vs.85).aspx

## ID3D11DeviceContext::IASetInputLayout

入力アセンブラーステージに入力レイアウトオブジェクトをバインドします。

https://msdn.microsoft.com/ja-jp/library/ee419688(v=vs.85).aspx