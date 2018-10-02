this page refers to [DirectXTK/Simple rendering](https://github.com/Microsoft/DirectXTK/wiki/Simple-rendering)

[[Next:No.08 3D shapes|No.08 3D shapes]]  
[[Prev:No.06 Drawing text|No.06 Drawing text]]  

# Setup
最初に[The basic game loop](https://github.com/Microsoft/DirectXTK/wiki/The-basic-game-loop)と[Adding the DirectX Tool Kit](https://github.com/Microsoft/DirectXTK/wiki/Adding-the-DirectX-Tool-Kit)を参考にプロジェクトを作成してください。

# Background
Direct3D11の描画指令を出すために、以下の設定を行うことと、オブジェクトを用意することが必要となります。

* 頂点の描画要素を含んだ_vertex buffer_
* _vertex buffer_内の頂点情報をメモリ上にレイアウトする_input layout_
  * 参考：[describes](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476180.aspx)
* 個々の頂点を解釈する（点・線・三角など）_primitive topology_の設定
* コンパイルされた_vertex shader_
* コンパイルされた_pixel shader_
* いくつかのオブジェクト
  * [rasterizer state](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476198.aspx)
  * [depth/stencil state](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476110.aspx)
  * [blend state](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476087.aspx)
  * [sampler state](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476207.aspx) (テクスチャを使用する場合)

このレッスンでは、[BasicEffect](https://github.com/Microsoft/DirectXTK/wiki/BasicEffect)オブジェクトがvertex shader、pixel shader を提供します。[VertexPositionColor](https://github.com/Microsoft/DirectXTK/wiki/VertexTypes)がinput layoutを、[CommonStates](https://github.com/Microsoft/DirectXTK/wiki/CommonStates)が`stock`stateオブジェクトを、**PrimitiveBatch**が vertex buffer と primitive topology を提供します。

_input layout_が_vertex buffer_と_vertex shader program_の橋渡しをする際に、Direct3Dオブジェクトは両者から作成されます。


# Drawing a triangle
**Game.h**内の`Game`クラスのprivateスコープに以下を追記してください
```
std::unique_ptr<DirectX::CommonStates> m_states;
std::unique_ptr<DirectX::BasicEffect> m_effect;
std::unique_ptr<DirectX::PrimitiveBatch<DirectX::VertexPositionColor>> m_batch;
Microsoft::WRL::ComPtr<ID3D11InputLayout> m_inputLayout;
```

**Game.cpp**内の`CreateDevice`に以下を追加してください
```
m_states = std::make_unique<CommonStates>(m_d3dDevice.Get());

m_effect = std::make_unique<BasicEffect>(m_d3dDevice.Get());
m_effect->SetVertexColorEnabled(true);

void const* shaderByteCode;
size_t byteCodeLength;

m_effect->GetVertexShaderBytecode(&shaderByteCode, &byteCodeLength);

DX::ThrowIfFailed(
	m_d3dDevice->CreateInputLayout(VertexPositionColor::InputElements,
		VertexPositionColor::InputElementCount,
		shaderByteCode, byteCodeLength,
		m_inputLayout.ReleaseAndGetAddressOf()));

m_batch = std::make_unique<PrimitiveBatch<VertexPositionColor>>(m_d3dContext.Get());
```

**Game.cpp**の`OnDeviceLost`に以下を追加してください
```
m_states.reset();
m_effect.reset();
m_batch.reset();
m_inputLayout.Reset();
```

**Game.cpp**の`Render`に以下を追加してください
```
m_d3dContext->OMSetBlendState(m_states->Opaque(), nullptr, 0xFFFFFFFF);
m_d3dContext->OMSetDepthStencilState(m_states->DepthNone(), 0);
m_d3dContext->RSSetState(m_states->CullNone());

m_effect->Apply(m_d3dContext.Get());

m_d3dContext->IASetInputLayout(m_inputLayout.Get());

m_batch->Begin();

VertexPositionColor v1(Vector3(0.f, 0.5f, 0.5f), Colors::Yellow);
VertexPositionColor v2(Vector3(0.5f, -0.5f, 0.5f), Colors::Yellow);
VertexPositionColor v3(Vector3(-0.5f, -0.5f, 0.5f), Colors::Yellow);

m_batch->DrawTriangle(v1, v2, v3);

m_batch->End();
```

Build & Runをすると、黄色い三角形が表示されていることがわかります。


# Pixel vs. normalized coordinates

上記の画像は、スクリーン解像度から独立した`-1`から`1`の座標系で描画されています。ウィンドウの大きさを変更しても、ウィンドウに対する三角形の大きさ（比率）は変わりません。もし代わりにスクリーンピクセル座標系([SpriteBatch](https://github.com/Microsoft/DirectXTK/wiki/SpriteBatch)で使用されていた)を使用したい場合は以下のようにします。

**Game.cpp**の`CreateResources`に以下を追加します
```
Matrix proj = Matrix::CreateScale(2.f / float(backBufferWidth),
	-2.f / float(backBufferHeight), 1.f) * Matrix::CreateTranslation(-1.f, 1.f, 0.f);
m_effect->SetProjection(proj);
```
> projection matrixは`Matrix::CreateOrthographicOffCenrter(0.f, float(backBufferWidth), float(backBufferHeight), 0.f, 0.f, 1.f);` としても作成できます

**Game.cpp**内の`Render`を以下のように修正してください
```
m_d3dContext->OMSetBlendState(m_states->Opaque(), nullptr, 0xFFFFFFFF);
m_d3dContext->OMSetDepthStencilState(m_states->DepthNone(), 0);
m_d3dContext->RSSetState(m_states->CullNone());

m_effect->Apply(m_d3dContext.Get());

m_d3dContext->IASetInputLayout(m_inputLayout.Get());

m_batch->Begin();

// ここの座標を変更する
VertexPositionColor v1(Vector3(400.f, 150.f, 0.f), Colors::Yellow);
VertexPositionColor v2(Vector3(600.f, 450.f, 0.f), Colors::Yellow);
VertexPositionColor v3(Vector3(200.f, 450.f, 0.f), Colors::Yellow);

m_batch->DrawTriangle(v1, v2, v3);

m_batch->End();
```

Build & Run すると、同じ画像が表示されます。しかし、ウィンドウの大きさを変えると、三角形の大きさも合わせて変わっていきます。

## Technicak notes
* shaderクラスのBasicEffectファミリは`DirectXTK.lib`に組み込まれたshader codeを静的なデータとして使用するため、実行時にシェーダーをコンパイルする必要も、ディスクからデータファイルをロードする必要もありません
* 内部的に、SpriteBatchとPrimitiveBatchは、CPU・GPU間で共有される特別な静的vertexバッファオブジェクトではなく動的なvertexバッファオブジェクトを使用します。一般的に、静的なvertexバッファはGPUのみがアクセスできるビデオメモリーに直接配置することができるため、可能であれば静的なvertexバッファを使用することをお勧めします。
* このレッスンではシェーダー内でテクスチャを使用していません。よって`sampler state object`を使う必要はありません。
* 必ず`SetVertexColorEnabled`を`GetVertexShaderBytecode`より前に呼び出してください。シェーダー置換の順序は実際にレンダリング結果に影響します。より詳しい情報は[IEffect](https://github.com/Microsoft/DirectXTK/wiki/IEffect) を参考にしてください。


# State Objects
`CullNone` を使用すると、ラスタライザステートは三角形と四角形（Direct3Dでは3角形を2つつなぎ合わせたもの）を任意の"winding order"で描画することを許可します。  
もし`Render`を以下のように修正したとすると
```
m_d3dContext->RSSetState(m_states->CullClockwise());
```
build & run しても何も表示されなくなります。なぜなら、三角形の"winding order"は時計回りで指定されるためです。  
もし、以下のように修正したならば
```
m_d3dContext->RSSetState( m_states->CullCounterClockwise() );
```
build & run すると三角形が表示されます。

'閉じたオブジェクト'は通常であれば[backface culling](https://en.wikipedia.org/wiki/Back-face_culling)がで起用されます。この設定は観測者の方を向いていない三角形を破棄し、ピクセルシェーダーが実行されるピクセルをへらす事によって、描画を高速化することができます。

> カリングは点・線のモードでは影響がありません

# Drawing a grid

**Game.h**の`Game`クラスのprivateスコープに以下を追加してください

```
DirectX::SimpleMath::Matrix m_world;
DirectX::SimpleMath::Matrix m_view;
DirectX::SimpleMath::Matrix m_proj;
```

**Game.cpp**の`CreateDevice`に以下を追加して下さい
```
m_world = Matrix::Identity;
```

**Game.cpp**の`CreateResources`に以下のように修正して下さい
```
m_view = Matrix::CreateLookAt(Vector3(2.f, 2.f, 2.f), Vector3::Zero, Vector3::UnitY);
	m_proj = Matrix::CreatePerspectiveFieldOfView(XM_PI / 4.f, float(backBufferWidth) / float(backBufferHeight), 0.1f, 10.f);

	m_effect->SetView(m_view);
	m_effect->SetProjection(m_proj);
```

**Game.cpp**の`Render`を以下のように修正してください
```
m_d3dContext->OMSetBlendState(m_states->Opaque(), nullptr, 0xFFFFFFFF);
m_d3dContext->OMSetDepthStencilState(m_states->DepthNone(), 0);
m_d3dContext->RSSetState(m_states->CullNone());

m_effect->Apply(m_d3dContext.Get());

m_d3dContext->IASetInputLayout(m_inputLayout.Get());

m_batch->Begin();

Vector3 xaxis(2.f, 0.f, 0.f);
Vector3 yaxis(0.f, 0.f, 2.f);
Vector3 origin = Vector3::Zero;

size_t divisions = 20;

for (size_t i = 0; i <= divisions ; ++i)
{
	float fPercent = float(i) / float(divisions);
	fPercent = (fPercent * 2.0f) - 1.0f;

	Vector3 scale = xaxis * fPercent + origin;

	VertexPositionColor v1(scale - yaxis, Colors::White);
	VertexPositionColor v2(scale + yaxis, Colors::White);
	m_batch->DrawLine(v1, v2);
}

for (size_t i = 0; i <= divisions; ++i) {
	float fPercent = float(i) / float(divisions);
	fPercent = (fPercent * 2.0f) - 1.0f;

	Vector3 scale = yaxis * fPercent + origin;

	VertexPositionColor v1(scale - xaxis, Colors::White);
	VertexPositionColor v2(scale + xaxis, Colors::White);
	m_batch->DrawLine(v1, v2);
}

m_batch->End();
```

Build & run するとグリッドが表示されます


[[Next:No.08 3D shapes|No.08 3D shapes]]  
[[Prev:No.06 Drawing text|No.06 Drawing text]]  