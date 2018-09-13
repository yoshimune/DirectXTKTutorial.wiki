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



[[Next:No.08 3D shapes|No.08 3D shapes]]  
[[Prev:No.06 Drawing text|No.06 Drawing text]]  