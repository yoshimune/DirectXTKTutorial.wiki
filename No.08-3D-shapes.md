this page refers to [DirectXTK/Simple rendering](https://github.com/Microsoft/DirectXTK/wiki/3D-shapes)

[[Next:No.09 Rendering a model|No.09 Rendering a model]]  
[[Prev:No.07 Simple rendering|No.07 Simple rendering]]  

---

前回まで、チュートリアル記事を書き写すのに時間をかけすぎている気がするので、今回から特に必要だと思ったところのみ書いていきます。

---

# BackGround

前回までは [PrimitiveBatch](https://github.com/Microsoft/DirectXTK/wiki/PrimitiveBatch) を使用して簡単なジオメトリをレンダリングしました。今回は**Geometric Primitive** を使用して、プロシージャルなシェイプを生成します。球・立方体などです。  
これらの3Dシェイプはレンダリングにより影響を与えます。index付きの頂点を扱うのと、静的ではなく動的に _vertex buffer_ と _index buffer_ を使用するためです。

# Drawing a sphere

**Game.h**

```cpp
DirectX::SimpleMath::Matrix m_world;
DirectX::SimpleMath::Matrix m_view;
DirectX::SimpleMath::Matrix m_proj;
std::unique_ptr<DirectX::GeometricPrimitive> m_shape;
```

**Game.cpp CreateDevice**

```cpp
m_shape = GeometricPrimitive::CreateSphere(m_d3dContext.Get());

m_world = Matrix::Identity;
```

**Game.cpp CreateResources**
```cpp
m_view = Matrix::CreateLookAt(Vector3(2.f, 2.f, 2.f), Vector3::Zero, Vector3::UnitY);
m_proj = Matrix::CreatePerspectiveFieldOfView(XM_PI / 4.f, float(backBufferWidth) / float(backBufferHeight), 0.1f, 10.f);
```

**Game.cpp OnDeviceLost**
```cpp
m_shape.reset();
```

**Game.cpp Render**
```
m_shape->Draw(m_world, m_view, m_proj);
```

**Game.cpp Update**
```cpp
m_world = Matrix::CreateRotationZ(cosf(time) * 2.f);
```

Build and Run
![01](images/No8/1.png)

# Drawing other build in shapes

`m_shape` の初期化を変えると別のシェイプになります。

**Game.cpp CreateDevice**
```cpp
//m_shape = GeometricPrimitive::CreateSphere(m_d3dContext.Get());
m_shape = GeometricPrimitive::CreateTorus(m_d3dContext.Get());
```

Build and Run
![02](images/No8/2.png)

他にもいろいろ

```cpp
m_shape = GeometricPrimitive::CreateCube(m_d3dContext.Get());

m_shape = GeometricPrimitive::CreateCone(m_d3dContext.Get());

m_shape = GeometricPrimitive::CreateCylinder(m_d3dContext.Get());

m_shape = GeometricPrimitive::CreateDodecahedron(m_d3dContext.Get()); // 十二面体

m_shape = GeometricPrimitive::CreateTeapot(m_d3dContext.Get());
```

# Adding textures to 3D shapes
[earth.bmp](https://github.com/Microsoft/DirectXTK/wiki/images/earth.bmp) をプロジェクトに追加してください

1. earth.bmp をプロジェクトフォルダに保存
2. プロジェクト → 既存の項目の追加

**Game.h**
```cpp
Microsoft::WRL::ComPtr<ID3D11ShaderResourceView> m_texture;
```

**Game.cpp CreateDevice**
```cpp
DX::ThrowIfFailed(CreateWICTextureFromFile(m_d3dDevice.Get(), L"earth.bmp", nullptr, m_texture.ReleaseAndGetAddressOf()));
```

**Game.cpp OnDeviceLost**
```cpp
m_texture.Reset();
```

**Game.cpp Render**
```cpp
m_shape->Draw(m_world, m_view, m_proj, Colors::White, m_texture.Get());
```

**Game.cpp Update**
```cpp
float time = float(timer.GetTotalSeconds());
m_world = Matrix::CreateRotationY(cosf(time) * 2.f);
```

Build and Run
![03](images/No8/3.png)


# Using custom lighting and effects

ライティングを [BasicEffect](https://github.com/Microsoft/DirectXTK/wiki/BasicEffect) のデフォルト設定から変えてみます。

**Game.h**
```cpp
std::unique_ptr<DirectX::BasicEffect> m_effect;
Microsoft::WRL::ComPtr<ID3D11InputLayout> m_inputLayout;
```

**Game.cpp CreateDevice**
```cpp
m_effect = std::make_unique<BasicEffect>(m_d3dDevice.Get());
m_effect->SetTextureEnabled(true);
m_effect->SetPerPixelLighting(true);
m_effect->SetLightingEnabled(true);
m_effect->SetLightEnabled(0, true);
m_effect->SetLightDiffuseColor(0, Colors::White);
m_effect->SetLightDirection(0, -Vector3::UnitZ);

m_shape = GeometricPrimitive::CreateSphere(m_d3dContext.Get());
m_shape->CreateInputLayout(m_effect.get(), m_inputLayout.ReleaseAndGetAddressOf());

DX::ThrowIfFailed(CreateWICTextureFromFile(m_d3dDevice.Get(), L"earth.bmp", nullptr, m_texture.ReleaseAndGetAddressOf()));

m_effect->SetTexture(m_texture.Get());

m_world = Matrix::Identity;
```

**Game.cpp CreateResources**
```cpp
m_effect->SetView(m_view);
m_effect->SetProjection(m_proj);
```

**Game.cpp OnDeviceLost**
```cpp
m_effect.reset();
m_inputLayout.Reset();
```

**Game.cpp Render**
```cpp
m_effect->SetWorld(m_world);
m_shape->Draw(m_effect.get(), m_inputLayout.Get());
```

Build and Run
![04](images/No8/4.png)


[[Next:No.09 Rendering a model|No.09 Rendering a model]]  
[[Prev:No.07 Simple rendering|No.07 Simple rendering]]  