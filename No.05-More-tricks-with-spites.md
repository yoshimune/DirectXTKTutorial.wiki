this page refers to [DirectXTK/More tricks with sprites](https://github.com/Microsoft/DirectXTK/wiki/More-tricks-with-sprites)

# Setup

最初に[The basic game loop](https://github.com/Microsoft/DirectXTK/wiki/The-basic-game-loop)と[Adding the DirectX Tool Kit](https://github.com/Microsoft/DirectXTK/wiki/Adding-the-DirectX-Tool-Kit)を参考にプロジェクトを作成してください。

# Animating sprites
スプライト位置を動かすことに加えて、スプライト自体を「パラパラ漫画」のようなアニメーションをさせることができます。

最初に[AnimatedTexture.h](https://github.com/Microsoft/DirectXTK/wiki/AnimatedTexture.h)をプロジェクトに追加してください。[AnimatedTexture](https://github.com/Microsoft/DirectXTK/wiki/AnimatedTexture)により詳しい情報があります。**プロジェクト/既存の項目の追加** で"AnimatedTexture.h"を追加してください。

次に[shipanimated.png](https://raw.githubusercontent.com/wiki/Microsoft/DirectXTK/images/shipanimated.png)をプロジェクトに追加してください。**プロジェクト/既存の項目の追加** で"shipanimated.png"を追加してください。

**Game.h** の先頭に以下を追加してください
```
#include "AnimatedTexture.h"
```

次に`Game`クラスのprivateスコープに以下の変数を追加してください
```
std::unique_ptr <DirectX::SpriteBatch> m_spriteBatch;
std::unique_ptr<AnimatedTexture> m_ship;
Microsoft::WRL::ComPtr<ID3D11ShaderResourceView> m_texture;
DirectX::SimpleMath::Vector2 m_shipPos;
```

次に **Game.cpp** の`CreateDevice`のTODOに以下を追加してください
```
m_spriteBatch = std::make_unique<SpriteBatch>(m_d3dContext.Get());

DX::ThrowIfFailed(CreateWICTextureFromFile(m_d3dDevice.Get(), L"shipanimated.png", nullptr, m_texture.ReleaseAndGetAddressOf()));

m_ship = std::make_unique<AnimatedTexture>();
m_ship->Load(m_texture.Get(), 4, 20);
```

**Game.cpp** 内の`CreateResources`に以下を追加します
```
m_shipPos.x = float(backBufferWidth / 2);
m_shipPos.y = float((backBufferHeight / 2) + (backBufferHeight / 4));
```

**Game.cpp** 内の`OnDeviceLost`のTODOに以下を追加します。
```
m_ship.reset();
m_spriteBatch.reset();
m_texture.Reset();
```

**Game.cpp** 内の`Render`のTODOに以下を追加します。
```
m_spriteBatch->Begin();
m_ship->Draw(m_spriteBatch.get(), m_shipPos);
m_spriteBatch->End();
```

Build & Runします。  
![Build01](images/No03_Build01.png)


# Creating a scrolling background
販売されているサイドスクロールゲームでは、背景が動いてまるで飛行機が飛んでいるように見せています。

[ScrollingBackground.h](https://github.com/Microsoft/DirectXTK/wiki/ScrollingBackground.h)をプロジェクトに追加してください。**既存の項目の追加** をお忘れなく。  
次に[starfield.png](https://github.com/Microsoft/DirectXTK/wiki/images/starfield.png)をプロジェクトに追加してください。  

**Game.h** の先頭に以下を追加してください
```
#include "ScrollingBackground.h"
```

`Game`クラスのprivateスコープ内に以下の変数を追加してください
```
std::unique_ptr<ScrollingBackground>m_stars;
Microsoft::WRL::ComPtr<ID3D11ShaderResourceView> m_backgroundTex;
```

**Game.cpp** 内、`CreateDevice`のTODOに以下を追加してください
```
DX::ThrowIfFailed(CreateWICTextureFromFile(m_d3dDevice.Get(), L"starfield.png", nullptr, m_backgroundTex.ReleaseAndGetAddressOf()));
m_stars = std::make_unique<ScrollingBackground>();
m_stars->Load(m_backgroundTex.Get());
```

**Game.cpp** 内、`CreateResources`のTODOに以下を追加してください
```
m_stars->SetWindow(backBufferWidth, backBufferHeight);
```

**Game.cpp** 内の `OnDeviceLost`TODOに以下を追加する。
```
m_stars.reset();
m_backgroundTex.Reset();
```

**Game.cpp** 内の`Render`のTODOを以下のように修正します
```
m_spriteBatch->Begin();
// 追加
m_stars->Draw(m_spriteBatch.get());
m_ship->Draw(m_spriteBatch.get(), m_shipPos);
m_spriteBatch->End();
```

**Game.cpp** 内の `Update`TODOに以下を追加する。
```
m_stars->Update(elapsedTime * 500);
```

Build & Runします。  
![Build01](images/No.5_build02.png)
