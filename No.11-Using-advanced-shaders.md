this page refers to [DirectXTK/Using advanced shaders](https://github.com/Microsoft/DirectXTK/wiki/Using-advanced-shaders)

[[Next:No.12 Creating custom shaders with DGSL|No.12 Creating custom shaders with DGSL]]  
[[Prev:No.10 Using skinned models|No.10 Using skinned models]]

# Environment mapping
[wood.dds](https://github.com/Microsoft/DirectXTK/wiki/wood.DDS)、[cubemap.dds](https://github.com/Microsoft/DirectXTK/wiki/cubemap.dds)をプロジェクトに追加してください。

**Game.h**
```cpp
DirectX::SimpleMath::Matrix m_world;
DirectX::SimpleMath::Matrix m_view;
DirectX::SimpleMath::Matrix m_proj;
std::unique_ptr<DirectX::CommonStates> m_states;
std::unique_ptr<DirectX::GeometricPrimitive> m_shape;
std::unique_ptr<DirectX::EnvironmentMapEffect> m_effect;
Microsoft::WRL::ComPtr<ID3D11InputLayout> m_inputLayout;
Microsoft::WRL::ComPtr<ID3D11ShaderResourceView> m_texture;
Microsoft::WRL::ComPtr<ID3D11ShaderResourceView> m_cubemap;
```

**Game.cpp CreateDevice**
```cpp
m_states = std::make_unique<CommonStates>(m_d3dDevice.Get());

m_effect = std::make_unique<EnvironmentMapEffect>(m_d3dDevice.Get());
m_effect->EnableDefaultLighting();

m_shape = GeometricPrimitive::CreateTeapot(m_d3dContext.Get());
m_shape->CreateInputLayout(m_effect.get(), m_inputLayout.ReleaseAndGetAddressOf());

DX::ThrowIfFailed(CreateDDSTextureFromFile(m_d3dDevice.Get(), L"wood.dds", nullptr, m_texture.ReleaseAndGetAddressOf()));

m_effect->SetTexture(m_texture.Get());

DX::ThrowIfFailed(CreateDDSTextureFromFile(m_d3dDevice.Get(), L"cubemap.dds", nullptr, m_cubemap.ReleaseAndGetAddressOf()));

m_effect->SetEnvironmentMap(m_cubemap.Get());

m_world = Matrix::Identity;
```

**Game.cpp CreateResources**
```cpp
m_view = Matrix::CreateLookAt(Vector3(2.f, 2.f, 2.f), Vector3::Zero, Vector3::UnitY);
m_proj = Matrix::CreatePerspectiveFieldOfView(XM_PI / 4.f, float(backBufferWidth) / float(backBufferHeight), 0.1f, 10.f);

m_effect->SetView(m_view);
m_effect->SetProjection(m_proj);
```

**Game.cpp OnDeviceLost**
```cpp
m_states.reset();
m_shape.reset();
m_effect.reset();
m_inputLayout.Reset();
m_texture.Reset();
m_cubemap.Reset();
```

**Game.cpp Render**
```cpp
m_effect->SetWorld(m_world);
m_shape->Draw(m_effect.get(), m_inputLayout.Get(), false, false, [=]{
	auto sampler = m_states->LinearWrap();
	m_d3dContext->PSSetSamplers(1, 1, &sampler);
});
```

**Game.cpp Update**
```cpp
float time = float(timer.GetTotalSeconds());
m_world = Matrix::CreateRotationZ(cosf(time) * 2.f);
```

Build and run  
![01](images/No11/1.png)

**Game.cpp Update**
```cpp
m_effect->SetFresnelFactor(cosf(time * 2.f));
```

Build and run  
![02](images/No11/2.png)  
時間とともに反射（フレネル反射）が変化するのがわかります。

# More to explore

* [NormalMapEffect](https://github.com/Microsoft/DirectXTK/wiki/NormalMapEffect)
  * [normal texture map](https://en.wikipedia.org/wiki/Normal_mapping)
  * [specular texture map](https://en.wikipedia.org/wiki/Specularity)
* [PBREffect](https://github.com/Microsoft/DirectXTK/wiki/PBREffect)
  * Disney-style
* [DualTextureEffect](https://github.com/Microsoft/DirectXTK/wiki/DualTextureEffect)
  * テクスチャ二枚
  * vertex/pixel ライティング非対応
  * 二枚目のテクスチャを[light map](https://en.wikipedia.org/wiki/Lightmap)として扱うことが多い
* [AlphaTestEffect](https://github.com/Microsoft/DirectXTK/wiki/AlphaTestEffect)
  * アルファテストを行う

[[Next:No.12 Creating custom shaders with DGSL|No.12 Creating custom shaders with DGSL]]  
[[Prev:No.10 Using skinned models|No.10 Using skinned models]]  