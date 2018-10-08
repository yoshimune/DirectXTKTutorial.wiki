this page refers to [DirectXTK/Creating custom shaders with DGSL](https://github.com/Microsoft/DirectXTK/wiki/Creating-custom-shaders-with-DGSL)

[[Next:No.13 Writing custom shaders|No.13 Writing custom shaders]]  
[[Prev:No.11 Using advanced shaders|No.11 Using advanced shaders]]

# Creating custom shaders using DGSL

自作のシェーダーを作る方法のうち一つは、ビジュアルデザイナーツールを使うことです。Visual Studio's DGSL Shader Designer などがあります。このツールでは、vertex shader は「固定」で pixel shader を自作することができます。デザイナーツールで作ったシェーダーは、`.DGSL .CSO`ファイルとしてコンパイルされます。これは実行時にロードすることができます。作られたシェーダーは8つのテクスチャ、tangent-space lighting、様々なエフェクトを含むことができます。

DirectX Tool Kit と一緒に使う場合は、手動で[DGSLEffect](https://github.com/Microsoft/DirectXTK/wiki/DGSLEffect)のインスタンスを作成し、[PrimitiveBatch](https://github.com/Microsoft/DirectXTK/wiki/PrimitiveBatch)と一緒に使います。また、Modelを使ってCMOから自動でロードすることができます。[DGSLEffectFactory](https://github.com/Microsoft/DirectXTK/wiki/EffectFactory)を提供する際に行われます。

# Rendering a sphere with out effect

[MyDGSLShader.dgsl](https://github.com/Microsoft/DirectXTK/wiki/MyDGSLShader.dgsl)、[billard15.dds](https://github.com/Microsoft/DirectXTK/wiki/billard15.dds)、[envmap.dds](https://github.com/Microsoft/DirectXTK/wiki/envmap.dds)、[ReadData.h](https://github.com/Microsoft/DirectXTK/wiki/ReadData.h)、[dgslsphere.inc](https://github.com/Microsoft/DirectXTK/wiki/dgslsphere.inc)をプロジェクトに追加してください。

ソリューションエクスプローラー内のプロジェクトを右クリックし、**ビルドの依存関係/ビルドのカスタマイズ**を選択してください。”ShaderGraphContentTask...”にチェックを入れてください。

![01](images/No12/1.png)

ソルーションエクスプローラー内で"MyDGSLShader.dgsl"を右クリックし、**プロパティ**を選択してください。項目の種類を"Shader Graph Content Pipeline"にしてください。

![02](images/No12/2.png)

**pch.h**
```cpp
#include "ReadData.h"
```

**Game.h**
```cpp
DirectX::SimpleMath::Matrix m_world;
DirectX::SimpleMath::Matrix m_view;
DirectX::SimpleMath::Matrix m_proj;
std::unique_ptr<DirectX::CommonStates> m_states;
std::unique_ptr<DirectX::DGSLEffect> m_effect;
Microsoft::WRL::ComPtr<ID3D11Buffer> m_shapeVB;
Microsoft::WRL::ComPtr<ID3D11Buffer> m_shapeIB;
Microsoft::WRL::ComPtr<ID3D11InputLayout> m_inputLayout;
Microsoft::WRL::ComPtr<ID3D11ShaderResourceView> m_texture;
Microsoft::WRL::ComPtr<ID3D11ShaderResourceView> m_texture2;
Microsoft::WRL::ComPtr<ID3D11PixelShader> m_pixelShader;
```

**Game.cpp namespace**
```
namespace
{
#include "dgslsphere.inc"
}
```

**Game.cpp CreateDevice**
```cpp
//static const D3D_FEATURE_LEVEL featureLevels [] =
//{
//    // TODO: Modify for supported Direct3D feature levels
//    D3D_FEATURE_LEVEL_11_1,
//    D3D_FEATURE_LEVEL_11_0,
//    D3D_FEATURE_LEVEL_10_1,
//    D3D_FEATURE_LEVEL_10_0,
//    D3D_FEATURE_LEVEL_9_3,
//    D3D_FEATURE_LEVEL_9_2,
//    D3D_FEATURE_LEVEL_9_1,
//};

static const D3D_FEATURE_LEVEL featureLevels[] =
{
	// TODO: Modify for supported Direct3D feature levels
	D3D_FEATURE_LEVEL_11_1,
	D3D_FEATURE_LEVEL_11_0,
	D3D_FEATURE_LEVEL_10_1,
	D3D_FEATURE_LEVEL_10_0,
};
```

**Game.cpp CreateDevice**
```cpp
m_states = std::make_unique<CommonStates>(m_d3dDevice.Get());

// Create DGSL Effect
auto blob = DX::ReadData(L"MyDGSLShader.cso");
DX::ThrowIfFailed(m_d3dDevice->CreatePixelShader(&blob.front(), blob.size(), nullptr, m_pixelShader.ReleaseAndGetAddressOf()));

m_effect = std::make_unique<DGSLEffect>(m_d3dDevice.Get(), m_pixelShader.Get());
m_effect->SetTextureEnabled(true);
m_effect->SetVertexColorEnabled(true);

DX::ThrowIfFailed(CreateDDSTextureFromFile(m_d3dDevice.Get(), L"billard15.dds", nullptr, m_texture.ReleaseAndGetAddressOf()));

m_effect->SetTexture(m_texture.Get());

DX::ThrowIfFailed(CreateDDSTextureFromFile(m_d3dDevice.Get(), L"envmap.dds", nullptr, m_texture2.ReleaseAndGetAddressOf()));

m_effect->SetTexture(1, m_texture2.Get());
m_effect->EnableDefaultLighting();

void const* shaderByteCode;
size_t byteCodeLength;

m_effect->GetVertexShaderBytecode(&shaderByteCode, &byteCodeLength);

DX::ThrowIfFailed(m_d3dDevice->CreateInputLayout(
	VertexPositionNormalTangentColorTexture::InputElements,
	VertexPositionNormalTangentColorTexture::InputElementCount,
	shaderByteCode, 
	byteCodeLength, 
	m_inputLayout.ReleaseAndGetAddressOf()));

// Create sphere geometory with DGSL vertex data
{
	D3D11_BUFFER_DESC desc = {};
	desc.ByteWidth = sizeof(g_sphereVB);
	desc.Usage = D3D11_USAGE_DEFAULT;
	desc.BindFlags = D3D11_BIND_VERTEX_BUFFER;

	D3D11_SUBRESOURCE_DATA initData = {};
	initData.pSysMem = g_sphereVB;

	DX::ThrowIfFailed(m_d3dDevice->CreateBuffer(&desc, &initData, m_shapeVB.ReleaseAndGetAddressOf()));
}

{
	D3D11_BUFFER_DESC desc = {};
	desc.ByteWidth = sizeof(g_sphereIB);
	desc.Usage = D3D11_USAGE_DEFAULT;
	desc.BindFlags = D3D11_BIND_INDEX_BUFFER;

	D3D11_SUBRESOURCE_DATA initData = {};
	initData.pSysMem = g_sphereIB;

	DX::ThrowIfFailed(m_d3dDevice->CreateBuffer(&desc, &initData, m_shapeIB.ReleaseAndGetAddressOf()));
}

m_world = Matrix::Identity;
```

**Game.cpp CreateResources**
```cpp
m_view = Matrix::CreateLookAt(Vector3(2.f, 2.f, 2.f), Vector3::Zero, Vector3::UnitY);
m_proj = Matrix::CreatePerspectiveFieldOfView(XM_PI / 4.f, float(backBufferWidth) / float(backBufferHeight), 0.1f, 10.f);
m_effect->SetViewport(float(backBufferWidth), float(backBufferHeight));
m_effect->SetView(m_view);
m_effect->SetProjection(m_proj);
```

**Game.cpp OnDeviceLost**
```cpp
m_states.reset();
m_effect.reset();
m_shapeVB.Reset();
m_shapeIB.Reset();
m_inputLayout.Reset();
m_texture.Reset();
m_texture2.Reset();
m_pixelShader.Reset();
```

**Game.cpp Render**
```cpp
m_effect->Apply(m_d3dContext.Get());

auto sampler = m_states->LinearWrap();
m_d3dContext->PSSetSamplers(0, 1, &sampler);

m_d3dContext->RSSetState(m_states->CullClockwise());
m_d3dContext->IASetIndexBuffer(m_shapeIB.Get(), DXGI_FORMAT_R16_UINT, 0);
m_d3dContext->IASetInputLayout(m_inputLayout.Get());

UINT stride = sizeof(VertexPositionNormalTangentColorTexture);
UINT offset = 0;
m_d3dContext->IASetVertexBuffers(0, 1, m_shapeVB.GetAddressOf(), &stride, &offset);
m_d3dContext->IASetPrimitiveTopology(D3D11_PRIMITIVE_TOPOLOGY_TRIANGLELIST);
m_d3dContext->DrawIndexed(_countof(g_sphereIB), 0, 0);
```

**Game.cpp Update**
```cpp
float time = float(timer.GetTotalSeconds());
m_effect->SetTime(time);
m_world = Matrix::CreateRotationZ(cosf(time) * 2.f);
m_effect->SetWorld(m_world);
```

Build and Run  
![03](images/No12/3.png)

## Technical notes
`GeometricPrimitive`は使用できません。DGSLレンダリングパイプラインは、頂点ごとのtangent情報を必要とするためです。したがって、このレッスンではカスタムvertex buffer/index buffer をロードしました。`VertexPositionNormalTangentColorTexture` というvertex構造体は、tangent情報を含んでいます。この頂点情報は常に`CMO`モデルと一緒に含まれます。

ここでのDGSLの例では必要ありませんが、このレッスンでは別のDGSL変数を設定する方法を示しました。**Update**と**CreateResources**で時間とビューポートを設定しています。

# Limitations

DGSLツールを使う上での主な制限は、作成されるシェーダーがShaderModel 4.0 PixelShaderとなることです。これはDirect3D feature level 10.0以上の環境が必要です。このレッスンでは9.x以下のレベルは排除しました。


[[Next:No.13 Writing custom shaders|No.13 Writing custom shaders]]  
[[Prev:No.11 Using advanced shaders|No.11 Using advanced shaders]]