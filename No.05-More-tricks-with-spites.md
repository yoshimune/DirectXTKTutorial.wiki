this page refers to [DirectXTK/More tricks with sprites](https://github.com/Microsoft/DirectXTK/wiki/More-tricks-with-sprites)

[[Next:No.06 Drawing text|No.06 Drawing text]]  
[[Prev:No.04 Sprites and textures|No.04 Sprites and textures]]  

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


# More to explore
これらのレッスンではSpriteBatchの表示を通して、多くの重要なテクニックを学ぶことができました。  
以下、より多くの情報が得られると思われる事項です。

* SpriteBatchはSpriteを異なるナンバーのモードを使ってソートすることができます。今回はデフォルトのソートモードである`SpriteSortMode_Defferd`を`Begin`で使用していました。もし多くの異なるテクスチャを描画するならば、`SpriteSortMode_Tecture`を使用すると良いでしょう。もし"layerDepth"のパラメータをソートに使用しているのならば、`SpriteSortMode_BackToFront`、または`SpriteSortMode_FrontToBack`を使用してください。これら全てのモードは、`End`が呼ばれるか内部vertex bufferが超過するまで実際には描画されません。もし`SpriteSortMode_Immediate`を使用した場合は、スプライトは`Draw`が呼ばれてすぐに描画されます。
* SpriteBatchはテクスチャをランタイム中に反転させることができます。`SpriteEffects_FlipHorizontally`,`SpriteEffects_FlipVertically`または`SpriteEffect_FlipBoth`を使用してください。デフォルトのeefectsの`Draw`パラメータは`SpriteEffects_None`になっています。
* 多くの異なるSpriteを描画する際に、何百ものテクスチャファイルをロードすることは、非効率であり潜在的なビデオメモリ浪費のとなります。解決方法としては、Spriteのイメージを一つ（または少数の）テクスチャにパックし、`Draw`でsourceRectangleを利用してイメージの一部をレンダリングすることです。このテクニックでさらに重要な情報は[SpriteSheet](https://github.com/Microsoft/DirectXTK/wiki/SpriteSheet)を参照してください。
* SpriteBatchクラスは、デバイスの回転情報を取り扱う"rotation mode"設定を持っています。**SetRotation** を`DXGI_MODE_ROTATION`設定とともに呼び出すと、最終的な表示が90度、180度、270度回転して表示されます。デフォルトの設定は`DXGI_MODE_ROTATION_IDENTITY`です
* `Begin`とともに"setCustomShaders"パラメーターを使うと、シェーダー設定をオーバーライドすることができ、別に実装されている"クロマキー合成"や"ノーマルマップ"のようなDirect3D stateをSpriteBatchとともに使用できます。
* `Begin`の"TransformationMatrix"パラメーターはSpriteレンダリングのためのカスタム変換を提供します。これはビューポートベースの最終的な表示と組み合わされます。しかし、もし`SetRotation(DXGI_MODE_ROTATION_UNSPECIFIED)`を使用している場合は、無効になります。デフォルト値は"identity matrix"となっています。
* [texture addressing](https://docs.microsoft.com/en-us/windows/desktop/api/d3d11/ne-d3d11-d3d11_texture_address_mode)を利用した特別なエフェクトのために[custom sampler states](https://github.com/Microsoft/DirectXTK/wiki/SpriteBatch#custom-render-states)を使用することができます


# Further reading
DirectX Tool Kit docs - [SpriteBatch](https://github.com/Microsoft/DirectXTK/wiki/SpriteBatch)

# Next lesson
[Drawing text](https://github.com/Microsoft/DirectXTK/wiki/Drawing-text)

[[Next:No.06 Drawing text|No.06 Drawing text]]  
[[Prev:No.04 Sprites and textures|No.04 Sprites and textures]]