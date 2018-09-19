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


