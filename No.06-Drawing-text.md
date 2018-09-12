this page refers to [DirectXTK/Drawing text](https://github.com/Microsoft/DirectXTK/wiki/Drawing-text)

[[Next:No.07 Simple rendering|No.07 Simple rendering]]  
[[Prev:No.05 More tricks with spites|No.05 More tricks with spites]]  

このレッスンではビットマップフォントとスプライトレンダラーを使用してテキストを描画する方法を学びます。

# Setup
最初に[The basic game loop](https://github.com/Microsoft/DirectXTK/wiki/The-basic-game-loop)と[Adding the DirectX Tool Kit](https://github.com/Microsoft/DirectXTK/wiki/Adding-the-DirectX-Tool-Kit)を参考にプロジェクトを作成してください。

# Creating a font
DirectX Tool Kit のテキストレンダラーはビットマップフォントを利用しています。よって最初のステップは`.spritefont`ファイルを作成することです。*makespritefont* コマンドラインを利用して、システム上からTrueTypeフォントをキャプチャーします。
* [MakeSpriteFont.exe](https://github.com/Microsoft/DirectXTK/releases/download/sep2016b/MakeSpriteFont.exe)をダウンロードし、プロジェクトフォルダ内に保存してください
* コマンドプロンプトをひらいて、プロジェクトフォルダまで移動してください

以下のコマンドを入力してください
```
MakeSpriteFont "Courier New" myfile.spritefont /FontSize:32
```

VisualStudioにて、**プロジェクト/既存の項目の追加**より"myfile.spritefont"を追加してください

> もしUWPアプリケーションを使用している場合は、手動で`myfile.spritefont`のVisualStudioプロパティを作成する必要があります

**Bold**形式フォントを取得するため、以下のコマンドを実行します
```
MakeSpriteFont "Courier New" myfileb.spritefont /FontSize:32 /FontStyle:Bold
```

以下、同様に
```
MakeSpriteFont "Courier New" myfilei.spritefont /FontSize:32 /FontStyle:Italic
MakeSpriteFont "Courier New" myfiles.spritefont /FontSize:32 /FontStyle:Strikeout
MakeSpriteFont "Courier New" myfileu.spritefont /FontSize:32 /FontStyle:Underline
```

# Loading a bitmap font
**Game.h**内の`Game`クラスのprivateスコープに以下を追加します

```
std::unique_ptr<DirectX::SpriteFont> m_font;
```

**Game.cpp**内`CreateDevice`のTODOに以下を追加します。
```
m_font = std::make_unique<SpriteFont>(m_d3dDevice.Get(), L"myfile.spritefont");
```

**Game.cpp**内`OnDeviceLost`のTODOに以下を追加します。
```
m_font.reset();
```

Build & Runをしてください。まだ画面には何も表示されませんが、フォントはロードされています。

> もしうまくBuild & Runできない場合、`myfile.spritefont`の保存場所が間違っているかもしれません。"デバッグ"設定の場合はワーキングディレクトリに変更されています。または、別の適切な場所に変更してください。`std::make_unique<SpriteFont>(...)`にブレークポイントを貼り、ステップ実行で問題を発見してください


# Drawing text using a font
**Game.h**内の`Game`クラスのprivateスコープに以下の変数を追加してください・

```
DirectX::SimpleMath::Vector2 m_fontPos;
std::unique_ptr<DirectX::SpriteBatch> m_spriteBatch;
```

**Game.cpp**内の`CreateDevice`のTODOに以下を追加してください
```
m_spriteBatch = std::make_unique<SpriteBatch>(m_d3dContext.Get());
```

**Game.cpp**内の`CreateResources`のTODOに以下を追加してください。
```
m_fontPos.x = backBufferWidth / 2.f;
m_fontPos.y = backBufferHeight / 2.f;
```
> もしUWPテンプレートを使用している場合は、`m_spriteBatch->SetRotation(m_outputRotation);`を追加し、ディスプレイの回転に対応できるようにしてください。

**Game.cpp**内の`OnDeviceLost`のTODOに以下を追加してください
```
m_spriteBatch.reset();
```

**Game.cpp**内の`Render`のTODOを以下のように修正してください
```
m_spriteBatch->Begin();
	const wchar_t* output = L"Hello World";
	Vector2 origin = m_font->MeasureString(output) / 2.f;
	m_font->DrawString(m_spriteBatch.get(), output, m_fontPos, Colors::White, 0.f, origin);
	m_spriteBatch->End();
```


# Using `sdd::wstring for text`
**Game.cpp**の`Render`を以下のように修正してください
```
std::wstring output = std::wstring(L"Hello") + std::wstring(L"World");
m_spriteBatch->Begin();
Vector2 origin = m_font->MeasureString(output.c_str()) / 2.f;
m_font->DrawString(m_spriteBatch.get(), output.c_str(), m_fontPos, Colors::White, 0.f, origin);
m_spriteBatch->End();
```
Build & Run すると、画面中央に文字列が表示されているのがわかります。  
![Build01](images/No06_build01.png)


# Using ASCII text
**pch.h** に以下の`#include`を追加してください

```
#include <locate>
#include <codecvt>
```

**Game.cpp**の`Render`を以下のように修正してください
```
const char *ascii = "Hello World";
std::wstring_convert<std::codecvt_utf8<wchar_t>> converter;
std::wstring output = converter.from_bytes(ascii);

m_spriteBatch->Begin();

Vector2 origin = m_font->MeasureString(output.c_str()) / 2.f;

m_font->DrawString(m_spriteBatch.get(), output.c_str(), m_fontPos, Colors::White, 0.f, origin);
m_spriteBatch->End();
```

Build & Runするとテキストが中央に表示されているのが確認できます。  
![Build01](images/No06_build02.png)

# Drop-shadow effect
**Game.cpp** 内の`Render`を以下のように修正します

```
m_spriteBatch->Begin();

const wchar_t* output = L"Hello World";
Vector2 origin = m_font->MeasureString(output) / 2.f;

m_font->DrawString(m_spriteBatch.get(), output, m_fontPos + Vector2(1.f, 1.f), Colors::Black, 0.f, origin);
m_font->DrawString(m_spriteBatch.get(), output, m_fontPos + Vector2(-1.f, 1.f), Colors::Black, 0.f, origin);

m_font->DrawString(m_spriteBatch.get(), output, m_fontPos, Colors::White, 0.f, origin);

m_spriteBatch->End();
```

Build & Runするとテキストにエフェクトがついているのが確認できます。  
![Build01](images/No06_build03.png)


# Outline effect
**Game.cpp** 内の`Render`を以下のように修正します

```
m_spriteBatch->Begin();

const wchar_t* output = L"Hello World";

Vector2 origin = m_font->MeasureString(output) / 2.f;

m_font->DrawString(m_spriteBatch.get(), output, m_fontPos + Vector2(1.f, 1.f), Colors::Black, 0.f, origin);
m_font->DrawString(m_spriteBatch.get(), output, m_fontPos + Vector2(1.f, -1.f), Colors::Black, 0.f, origin);
m_font->DrawString(m_spriteBatch.get(), output, m_fontPos + Vector2(-1.f, 1.f), Colors::Black, 0.f, origin);
m_font->DrawString(m_spriteBatch.get(), output, m_fontPos + Vector2(-1.f, -1.f), Colors::Black, 0.f, origin);

m_font->DrawString(m_spriteBatch.get(), output, m_fontPos, Colors::White, 0.f, origin);

m_spriteBatch->End();
```

![Build01](images/No06_build04.png)

# More to explore
* もし文字をクラシックコンソールアプリケーションのようにレンダリングしたい場合は[TextConsole](https://github.com/Microsoft/DirectXTK/wiki/TextConsole)を参照してください
* もしXboxコントローラーボタンアートワークをスタンダードのテキストで構成する場合は[ControllerFont](https://github.com/Microsoft/DirectXTK/wiki/ControllerFont)を参照してください

# Further reading
DirectX Tool Kit docs [SpriteBatch](https://github.com/Microsoft/DirectXTK/wiki/SpriteBatch), [SpriteFont](https://github.com/Microsoft/DirectXTK/wiki/SpriteFont), [MakeSpriteFont](https://github.com/Microsoft/DirectXTK/wiki/MakeSpriteFont)

# Next Lesson
[Simple rendering](https://github.com/Microsoft/DirectXTK/wiki/Simple-rendering)

[[Next:No.07 Simple rendering|No.07 Simple rendering]]  
[[Prev:No.05 More tricks with spites|No.05 More tricks with spites]]  
