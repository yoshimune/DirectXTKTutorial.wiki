this page refers to [DirectXTK/Writing custom shaders](https://github.com/Microsoft/DirectXTK/wiki/Writing-custom-shaders)

[[Next:No.14 Using HDR rendering|No.13 Using HDR rendering]]  
[[Prev:No.12 Creating custom shaders with DGSL|No.12 Creating custom shaders with DGSL]]

# Creating custom shaders with HLSL

一般的なアプローチは、自分でHLSLシェーダーを書いてコンパイルすることです。このレッスンでは、自作のピクセルシェーダーと、[SpriteBatch](https://github.com/Microsoft/DirectXTK/wiki/SpriteBatch)に依存するバーテックスシェーダーを書きます。すべてのHLSLシェーダー（バーテックスシェーダー、ピクセルシェーダー、ジオメトリシェーダー、ハルシェーダー、ドメインシェーダー、コンピュートシェーダー）は同一の基本原理に即しています。

# Setting up our test scene
[sunset.jpg](https://github.com/Microsoft/DirectXTK/wiki/images/sunset.jpg) をプロジェクトに追加してください

**Game.h**
```cpp
std::unique_ptr<DirectX::CommonStates> m_states;
std::unique_ptr<DirectX::SpriteBatch> m_spriteBatch;
std::unique_ptr<DirectX::GeometricPrimitive> m_shape;
Microsoft::WRL::ComPtr<ID3D11ShaderResourceView> m_background;
DirectX::SimpleMath::Matrix m_world;
DirectX::SimpleMath::Matrix m_view;
DirectX::SimpleMath::Matrix m_projction;
RECT m_fullscreenRect;
```

**Game.cpp CreateDevice**
```cpp
DX::ThrowIfFailed(CreateWICTextureFromFile(m_d3dDevice.Get(), L"sunset.jpg", nullptr, m_background.ReleaseAndGetAddressOf()));

m_states = std::make_unique<CommonStates>(m_d3dDevice.Get());
m_spriteBatch = std::make_unique <SpriteBatch>(m_d3dContext.Get());
m_shape = GeometricPrimitive::CreateTorus(m_d3dContext.Get());

m_view = Matrix::CreateLookAt(Vector3(0.f, 3.f, -3.f), Vector3::Zero, Vector3::UnitY);
```

**Game.cpp CreateResources**
```cpp
m_fullscreenRect.left = 0;
m_fullscreenRect.top = 0;
m_fullscreenRect.right = backBufferWidth;
m_fullscreenRect.bottom = backBufferHeight;

m_projction = Matrix::CreatePerspectiveFieldOfView(XM_PIDIV4, float(backBufferWidth) / float(backBufferHeight), 0.01f, 100.f);
```

**Game.cpp OnDeviceLost**
```cpp
m_states.reset();
m_spriteBatch.reset();
m_shape.reset();
m_background.Reset();
```

**Game.cpp Update**
```cpp
float totalTime = static_cast<float>(timer.GetTotalSeconds());

m_world = Matrix::CreateRotationZ(totalTime / 2.f) * Matrix::CreateRotationY(totalTime) * Matrix::CreateRotationX(totalTime * 2.f);
```

**Game.cpp Render**
```cpp
m_spriteBatch->Begin();
m_spriteBatch->Draw(m_background.Get(), m_fullscreenRect);
m_spriteBatch->End();

m_shape->Draw(m_world, m_view, m_projction);
```

**Game.cpp** の **Clear** を修正します。`ClearRenderTargetView` を削除してください。  
全画面のスプライトを最初に描画します。スプライトは全てのピクセルをセットします。depth/stencil バッファももちろんクリアする必要があります。

```cpp
//m_d3dContext->ClearRenderTargetView(m_renderTargetView.Get(), Colors::CornflowerBlue);
//m_d3dContext->ClearDepthStencilView(m_depthStencilView.Get(), D3D11_CLEAR_DEPTH | D3D11_CLEAR_STENCIL, 1.0f, 0);
m_d3dContext->ClearDepthStencilView(m_depthStencilView.Get(), D3D11_CLEAR_DEPTH, 1.0f, 0);

m_d3dContext->OMSetRenderTargets(1, m_renderTargetView.GetAddressOf(), m_depthStencilView.Get());
```

Build and Run  
![01](images/No13/1.png)

# Compiling and loading shaders

[Bloom.hlsli](https://github.com/Microsoft/DirectXTK/wiki/Bloom.hlsli)、[BloomCombine.hlsl](https://github.com/Microsoft/DirectXTK/wiki/BloomCombine.hlsl)、[BloomExtract.hlsl](https://github.com/Microsoft/DirectXTK/wiki/BloomExtract.hlsl)、[GaussianBlur.hlsl](https://github.com/Microsoft/DirectXTK/wiki/GaussianBlur.hlsl)、[ReadData.h](https://github.com/Microsoft/DirectXTK/wiki/ReadData.h) をプロジェクトに追加してください。

追加したプログラムのうち拡張子が`.hlsl`となっているもののプロパティを変更します。ソリューションエクスプローラーから右クリックで**プロパティ**を選択してください。**構成**が「すべての構成」、**プラットフォーム**が全てのプラットフォームになっていることを確認してください。**構成プロパティ/HLSLコンパイラ/全般**のなかのシェーダーの種類を**ピクセルシェーダー**に変更してください。

![02](images/No13/2.png)

**pch.h** 
```cpp
#include "ReadData.h"
```

**Game.h**
```cpp
Microsoft::WRL::ComPtr<ID3D11PixelShader> m_bloomExtractPS;
Microsoft::WRL::ComPtr<ID3D11PixelShader> m_bloomCombinePS;
Microsoft::WRL::ComPtr<ID3D11PixelShader> m_gaussianBlurPS;

Microsoft::WRL::ComPtr<ID3D11Buffer> m_bloomParams;
Microsoft::WRL::ComPtr<ID3D11Buffer> m_blurParamsWidth;
Microsoft::WRL::ComPtr<ID3D11Buffer> m_blurParamsHeight;
```

**Game.cpp namespace**
```cpp
namespace
{
	struct VS_BLOOM_PARAMETERS
	{
		float bloomThreshold;
		float blurAmount;
		float bloomIntensity;
		float baseIntensity;
		float bloomSaturation;
		float baseSaturation;
		uint8_t na[8];
	};

	static_assert(!(sizeof(VS_BLOOM_PARAMETERS) % 16), "VS_BLOOM_PARAMETERS needs to be 16 bytes aligned.");

	struct VS_BLUR_PARAMETERS
	{
		static const size_t SAMPLE_COUNT = 15;

		XMFLOAT4 sampleOffsets[SAMPLE_COUNT];
		XMFLOAT4 sampleWeights[SAMPLE_COUNT];

		void SetBlurEffectParameters(float dx, float dy, const VS_BLOOM_PARAMETERS& params)
		{
			sampleWeights[0].x = ComputeGaussian(0, params.blurAmount);
			sampleOffsets[0].x = sampleOffsets[0].y = 0.f;

			float totalWeights = sampleWeights[0].x;

			// Add pairs of additional sample taps, positioned
			// along a line in both directions from the center
			for (size_t i = 0; i < SAMPLE_COUNT / 2; i++)
			{
				// Store weights for the positive and regative taps
				float weight = ComputeGaussian(float(i + 1.f), params.blurAmount);

				sampleWeights[i * 2 + 1].x = weight;
				sampleWeights[i * 2 + 2].x = weight;

				totalWeights += weight * 2;

				// To get the maximum amount of blurring from a limited number of pixel shader samples,
				// we take advantage of the bilinear filtering hardware inside the texture fetch uint.
				// If we position our texture coordinates exactly halfway between two texels, 
				// the filtering uint will average them for us, giving two samples for the price of one.
				// This allows us to step in uints of two texels per sample, rather than just one at a time.
				// The 1.5 offset kicks things off by positioning us nicely in between two texels.
				float sampleOffset = float(i) * 2.f + 1.5f;

				Vector2 delta = Vector2(dx, dy) * sampleOffset;

				//Store texture coordinate offsets for the positive and negative taps.
				sampleOffsets[i * 2 + 1].x = delta.x;
				sampleOffsets[i * 2 + 1].y = delta.y;
				sampleOffsets[i * 2 + 2].x = -delta.x;
				sampleOffsets[i * 2 + 2].y = -delta.y;
			}

			for (size_t i = 0;i < SAMPLE_COUNT;i++)
			{
				sampleWeights[i].x /= totalWeights;
			}
		}

	private:
		float ComputeGaussian(float n, float theta)
		{
			return (float)((1.0 / sqrtf(2 * XM_PI * theta)) * expf(-(n * n) / (2 * theta * theta)));
		}
	};

	static_assert(!(sizeof(VS_BLUR_PARAMETERS) % 16), "VS_BLUR_PARAMETERS needs to be 16 bytes aligned");

	enum BloomPresets
	{
		Default = 0,
		Soft,
		Desaturated,
		Saturated,
		Blurry,
		Subtle,
		None
	};

	BloomPresets g_Bloom = Default;

	static const VS_BLOOM_PARAMETERS g_BloomPresets[] =
	{
		// Thresh	Blur	Bloom	Base	BloomSat	BaseSat
		{ 0.25f,	4,		1.25f,	1,		1,			1}, // Default
		{ 0,		3,		1,		1,		1,			1}, // Soft
		{ 0.5f,		8,		2,		1,		0,			1}, // Desaturated
		{ 0.25f,	4,		2,		1,		2,			0}, // Saturated
		{ 0,		2,		1,		0.1f,	1,			1}, // Blurry
		{ 0.5f,		2,		1,		1,		1,			1}, // Subtle
		{ 0.25f,	4,		1.25f,	1,		1,			1}, // None
	};
}
```

**Game.cpp CreateDevice**
```cpp
auto blob = DX::ReadData(L"BloomExtract.cso");
DX::ThrowIfFailed(m_d3dDevice->CreatePixelShader(blob.data(), blob.size(), nullptr, m_bloomExtractPS.ReleaseAndGetAddressOf()));

blob = DX::ReadData(L"BloomCombine.cso");
DX::ThrowIfFailed(m_d3dDevice->CreatePixelShader(blob.data(), blob.size(), nullptr, m_bloomCombinePS.ReleaseAndGetAddressOf()));

blob = DX::ReadData(L"GaussianBlur.cso");
DX::ThrowIfFailed(m_d3dDevice->CreatePixelShader(blob.data(), blob.size(), nullptr, m_gaussianBlurPS.ReleaseAndGetAddressOf()));

{
	CD3D11_BUFFER_DESC cbDesc(sizeof(VS_BLOOM_PARAMETERS), D3D11_BIND_CONSTANT_BUFFER);
	D3D11_SUBRESOURCE_DATA initData;
	initData.pSysMem = &g_BloomPresets[g_Bloom];
	initData.SysMemPitch = sizeof(VS_BLOOM_PARAMETERS);
	DX::ThrowIfFailed(m_d3dDevice->CreateBuffer(&cbDesc, &initData, m_bloomParams.ReleaseAndGetAddressOf()));
}

{
	CD3D11_BUFFER_DESC cbDesc(sizeof(VS_BLUR_PARAMETERS), D3D11_BIND_CONSTANT_BUFFER);
	DX::ThrowIfFailed(m_d3dDevice->CreateBuffer(&cbDesc, nullptr, m_blurParamsHeight.ReleaseAndGetAddressOf()));
}
```

**Game.cpp CreateResouces**
```cpp
VS_BLUR_PARAMETERS blurData;
blurData.SetBlurEffectParameters(1.f / (backBufferWidth / 2), 0, g_BloomPresets[g_Bloom]);
m_d3dContext->UpdateSubresource(m_blurParamsWidth.Get(), 0, nullptr, &blurData, sizeof(VS_BLUR_PARAMETERS), 0);

blurData.SetBlurEffectParameters(0, 1.f / (backBufferHeight / 2), g_BloomPresets[g_Bloom]);
m_d3dContext->UpdateSubresource(m_blurParamsHeight.Get(), 0, nullptr, &blurData, sizeof(VS_BLUR_PARAMETERS), 0);
```

**Game.cpp OnDeviceLost**
```cpp
m_bloomExtractPS.Reset();
m_bloomCombinePS.Reset();
m_gaussianBlurPS.Reset();

m_bloomParams.Reset();
m_blurParamsWidth.Reset();
m_blurParamsHeight.Reset();
```

#### トラブルシューティング

以下のエラーが出てビルドが通らない場合
```
重大度レベル	コード	説明	プロジェクト	ファイル	行	抑制状態
エラー	X3530	invalid register specification, expected 'b' binding	DirectXTKTutorial	 GaussianBlur.hlsl	6	
```

**GaussianBlur.hlsl** の内容を以下の用に修正してください

修正前
```hlsl
cbuffer VS_BLUR_PARAMETERS : register(c0)
```

修正後
```hlsl
cbuffer VS_BLUR_PARAMETERS : register(b0)
```

参考：[シェーダー定数 (DirectX HLSL)](https://msdn.microsoft.com/ja-jp/library/ee418283(v=vs.85).aspx)

[[Next:No.14 Using HDR rendering|No.13 Using HDR rendering]]  
[[Prev:No.12 Creating custom shaders with DGSL|No.12 Creating custom shaders with DGSL]]