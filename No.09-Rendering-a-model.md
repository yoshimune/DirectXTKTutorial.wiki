this page refers to [DirectXTK/Rendering a model](https://github.com/Microsoft/DirectXTK/wiki/Rendering-a-model)

[[Next:No.10 Using skinned models|No.10 Using skinned models]]  
[[Prev:No.08 3D shapes|No.08 3D shapes]]  


# Creating a model
ビルドプロセスはfbxやobjなどのフォーマットをランタイムでレンダリングしやすいようにコンバートします。

VisualStudioはOBJやFBXをCMOにコンバートするビルトインシステムを持っています。[ここ](http://msdn.microsoft.com/en-us/library/hh972446.aspx)を参考にしてください

このチュートリアルでは、[DirectXMesh](http://go.microsoft.com/fwlink/?LinkID=324981) をつかてメッシュをコンバートします。[cup._obj](https://github.com/Microsoft/DirectXTK/wiki/cup._obj)、[cup.mtl](https://github.com/Microsoft/DirectXTK/wiki/cup.mtl)、[cup.jpg](https://github.com/Microsoft/DirectXTK/wiki/images/cup.jpg) をダウンロードし、プロジェクトディレクトリに追加してください。cup.jpg のみプロジェクトに追加してください。

[Meshconvert.exe](https://github.com/Microsoft/DirectXMesh/releases/download/aug2018/meshconvert.exe) を使用してコンバートします

1. [Meshconvert.exe](https://github.com/Microsoft/DirectXMesh/releases/download/aug2018/meshconvert.exe)をダウンロードする
1. [cup._obj](https://github.com/Microsoft/DirectXTK/wiki/cup._obj)、[cup.mtl](https://github.com/Microsoft/DirectXTK/wiki/cup.mtl) をダウンロードする
1. 以下のコマンドを実行
```shell
meshconvert cup._obj -cmo -nodds -flipz -y
```

コンバートされたcup.cmoをプロジェクトに追加してください。

# Drawing a model

**Game.h**
```cpp
DirectX::SimpleMath::Matrix m_world;
DirectX::SimpleMath::Matrix m_view;
DirectX::SimpleMath::Matrix m_proj;

std::unique_ptr<DirectX::CommonStates> m_states;
std::unique_ptr<DirectX::IEffectFactory> m_fxFactory;
std::unique_ptr<DirectX::Model> m_model;
```

**Gane.cpp CreateDevice**
```cpp
m_states = std::make_unique<CommonStates>(m_d3dDevice.Get());
m_fxFactory = std::make_unique<EffectFactory>(m_d3dDevice.Get());
m_model = Model::CreateFromCMO(m_d3dDevice.Get(), L"cup.cmo", *m_fxFactory);
m_world = Matrix::Identity;
```

**Game.cpp CreateResources**
```cpp
m_view = Matrix::CreateLookAt(Vector3(2.f, 2.f, 2.f), Vector3::Zero, Vector3::UnitY);
m_proj = Matrix::CreatePerspectiveFieldOfView(XM_PI / 4.f, float(backBufferWidth) / float(backBufferHeight), 0.1f, 10.f);
```

**Game.cpp OnDeviceLost**
```cpp
m_states.reset();
m_fxFactory.reset();
m_model.reset();
```

**Game.cpp Render**
```cpp
m_model->Draw(m_d3dContext.Get(), *m_states, m_world, m_view, m_proj);
```

**Game.cpp Update**
```cpp
float time = float(timer.GetTotalSeconds());
m_world = Matrix::CreateRotationZ(cosf(time) * 2.f);
```

Build and Run
![01](images/No9/1.png)


# Updating effects settings in a model

Modelクラスは自動でロード済みマテリアルのためのエフェクトを作成します。マテリアルにはデフォルトでライティングパラメータをセットされています。変更するには**Model::UpdateEffects**関数を使います。エフェクトシステムを柔軟に使うので、最初に[C++ Run-Time Type Information](https://msdn.microsoft.com/en-us/library/b2ay8610.aspx) (RTTI) を有効にします。実行時にサポートされている様々ななインターフェイスを安全に検出するためです。  

1. **プロジェクト/プロパティ**を開く
2. **構成プロパティ/`C/C++`/言語**を洗濯
3. **ランタイム型情報を有効にする** をオンにする

![02](images/No9/2.png)

**Game.cpp CreateDevice**
```cpp
m_model->UpdateEffects([](IEffect* effect)
	{
		auto lights = dynamic_cast<IEffectLights*>(effect);
		if (lights)
		{
			lights->SetLightingEnabled(true);
			lights->SetPerPixelLighting(true);
			lights->SetLightEnabled(0, true);
			lights->SetLightDiffuseColor(0, Colors::Gold);
			lights->SetLightEnabled(1, false);
			lights->SetLightEnabled(2, false);
		}

		auto fog = dynamic_cast<IEffectFog*>(effect);
		if (fog)
		{
			fog->SetFogEnabled(true);
			fog->SetFogColor(Colors::CornflowerBlue);
			fog->SetFogStart(3.f);
			fog->SetFogEnd(4.f);
		}
	});
```

Build and Run
![03](images/No9/3.png)

# Using DGSL shaders for the model

このレッスンでは、[BasicEffect](https://github.com/Microsoft/DirectXTK/wiki/BasicEffect)、[DualTextureEffect](https://github.com/Microsoft/DirectXTK/wiki/DualTextureEffect)、[SkinnedEffect](https://github.com/Microsoft/DirectXTK/wiki/SkinnedEffect)を作成する[EffectFactory](https://github.com/Microsoft/DirectXTK/wiki/EffectFactory)を利用しました。CMOsとVisualStudio3Dパイプラインでは、代わりに[DGSLEffect](https://github.com/Microsoft/DirectXTK/wiki/DGSLEffect)を利用できます。

**Game.cpp CreateDevice**
```cpp
//m_fxFactory = std::make_unique<EffectFactory>(m_d3dDevice.Get());
m_fxFactory = std::make_unique<DGSLEffectFactory>(m_d3dDevice.Get());
```

Build and Run
![04](images/No9/4.png)

`DGSLEffect`はフォグをサポートしていないため、フォグが見えなくなります。  
フォグが見えないのは、"cup.cmo"に利用されているビルトインのDGSLシェーダーがランバートとフォンをのみを実装し、フォグの実装をしていないためです。`DGSLEffectFactory`では`Model`と [IEffect](https://github.com/Microsoft/DirectXTK/wiki/IEffect) インターフェースをDGSLシェーダーをより複雑にカスタムすることがサポートされています。[visual editor to build pixel shaders](http://msdn.microsoft.com/en-us/library/hh873117.aspx)を参考にしてください。



[[Next:No.10 Using skinned models|No.10 Using skinned models]]  
[[Prev:No.08 3D shapes|No.08 3D shapes]]  

