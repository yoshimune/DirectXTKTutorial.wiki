# ComPtr
`Microsoft::WRL::ComPtr`はCOMオブジェクトのためのC++スマートポインタテンプレートです。COMはWindows Runtime(WinRT)のC++プログラミングに広く使われています。Win32デスクトップアプリケーションでも動作します。ATLの`CComPtr`に似た作りですが、いくつかの使いやすい改良が加えられています。`Microsoft::WRL::ComPtr`はWindows 8.x SDKとWindows 10 SDKに含まれており、これはATLとは違い、ExpressバージョンのVisualStudioで使用できます。_DirectX Tool Kit_にてCOM参照回数の管理のために広く使われています。

# COM Component Object Model

COMはプラットフォームに依存しない、相互に作用するバイナリソフトウェアコンポーネントを構築するための分散型オブジェクト指向システムです。  
COMを理解するためには、オブジェクト指向言語を学ぶことではなく基礎的なことを学ぶことが重要です。  
COMはアプリケーションの構造化方法も指定しません。言語構造・実装方法の詳細はアプリケーション開発者に委ねられています。
COMはCOMオブジェクト（COMコンポーネントとも呼ばれる）を他のオブジェクトとやりとりすることを可能にするオブジェクトモデルとプログラミング要件を指定します。これらのオブジェクトは単一のプロセス内、別のプロセス内、リモートコンピュータ上に存在することもできます。別のプログラム言語で書くことができ、構造的に全く異なっているかもしれません。そのため、COMは _binary standard_ と呼ばれています（ _standard_ とはプログラムがバイナリマシンコードに変換された後に適用されるということ）。


https://docs.microsoft.com/en-us/windows/desktop/com/the-component-object-model
https://docs.microsoft.com/en-us/windows/desktop/com/component-object-model--com--portal
https://www.kekyo.net/2015/12/21/5510

## Header
```cpp
#include <wrl.h>
// or
#include <wrl/client.h>
```

## Namespace
C++でのベストプラクティスは、`.h`ヘッダーファイル内では完全修飾された名前を使用することです。

```cpp
Microsoft::WRL::ComPtr<T> variable;
```

`.cpp`ファイル内では、モジュールに以下を追加してComPtrを冗長に記述しないようにしてください
```cpp
using Microsoft::WRL::ComPtr;

ComPtr<T> variable;
```

## Calling Direct3D functions
`*`（つまりポインタ）を取得するDirect3D関数を呼び出すなど、生のポインタを取得する必要がある場合は`Get()`を使用してください
```cpp
ComPtr<ID3D11RasterizerState> rasterState;

device->RSSetState( rasterState.Get() );
```

>なぜ`.get()`と`.Get()`を使用してスマートポインタから通常のポインタへ変換する必要があるのかを知りたい場合は[この投稿](https://herbsutter.com/2012/06/21/reader-qa-why-dont-modern-smart-pointers-implicitly-convert-to/)を参照してください

多くのDirect3DAPIは実際にCOMオブジェクトのポインタ配列を取得します。なぜなら、APIは一つ以上のオブジェクトを一度に渡すことができるためです。一つだけ渡す時、大抵 `GetAddressOf()` 関数を使います。なぜならば、`**`(ポインタのポインタ)を引数として渡すためです。`operator&` は `ReleaseAndGetAddressOf()` にマップされているため、入力配列へのポインタを取得するDirect3D関数を呼び出す時、単一のポインタを渡しているので、明示的に`GetAddressOf()`を使用してください。

```cpp
context->OMSetRenderTargets(1, m_renderTargetView.GetAddressOf(),
    m_depthStencilView.Get());
// or
auto rt = m_renderTargetView.Get();
context->OMSetRenderTargets(1, &rt, m_depthStencilView.Get());
```

例えば、`context->OMSetRenderTargets(1, &m_renderTarget, m_depthStencilView.Get());` を使った場合、 `m_renderTargetView` 変数は `OMSetRenderTargets` が呼ばれる前に開放され、結果はクラッシュする可能性があります。

もしDirect3Dインターフェイスポインタ配列を構築する場合、 `ComPtr<T>` を `T*` に変換する方法が無いため、一つのローカル変数として構築する必要があります。

```cpp
ID3D11SamplerState* samplers[] = { sampler1.Get(), sampler2.Get() };
context->PSSetSamplers(0, _countof(samplers), samplers);
```

# Initialization
一般的に、新しくComPtrを作成した後COM作成ファンクションかファクトリを使う場合、ComPtrがnullになっているのが既知であるので `GetAddressOf()` を使うことができます。

```cpp
ComPtr<ID3D11Device> device;

hr = D3D11CreateDevice( ..., device.GetAddressOf(), ...);
// or
hr = D3D11CreateDevice(..., &device, ...);
```

もしComPtrをクラスのメンバーとして使用する場合、 `ReleaseAndGetAddressOf()` を使用し確実に存在するオブジェクト参照が正しく開放されるようにしてください。`operator&` のオーバーロードは `ReleaseAndGetAddressOf()` と同じように使えます。しかし、明確なメソッド名の使用はコードを読みやすくします。

```cpp
ComPtr<ID3D11Device> m_device;

hr = D3D11CreateDevice( ..., device.ReleaseAndGetAddressOf(), ...);
// or
hr = D3D11CreateDevice(..., &m_device, ...);
```

> ATLのCComPtrはリソースリークを引き起こす可能性のある `operator&` のオブジェクトが常にnullであると警告します。

# Parameters
ComPtr変数を値として渡すと、参照カウントが増加または減少することに注意してください。固定参照のスマートポインタで渡すか、未処理のポインタを変わりに渡すことで回避することができます。未処理のポインタは通常より柔軟な選択となります。しかし、呼び出し側で`Get()`を使用する必要があります。

```cpp
void func(const Microsofe::WRL::ComPtr<T>& param);
// or
void func(T* param);
```

コンストラクタにComPtrを渡す時、通常新しいクラスに参照カウントを増加させ、 未処理のポインタを新しく `ComPtr<T>` として割り当てるか、または `ComPtr<T>` を別のものにコピーすることによって自動で処理されるようにします。

# Obtaining new interfaces

Comptrは、`QueryInterface`がCOMオブジェクトを呼ぶための多くの単純な構文を提供します。

```cpp
ComPtr<ID3D11Device> device;

hr = D3D11CreateDevice( ..., device.GetAddressOf(), ... );
if (SUCCEEDED(hr))
   // device created

ComPtr<ID3D11Device1> device1;
hr = device.As( &device1 );
if (SUCCEEDED(hr))
{
    // was able to obtain the ID3DDevice1 interface
    // (we are on a DirectX 11.1+ system)
    device1->...
}

ComPtr<ID3D11Debug> d3dDebug;
hr = device.As( &d3dDebug );
if (SUCCEEDED(hr))
{
    // was able to obtain the ID3D11Debug interface
    d3dDebug->...
}
```

> `CopyTo` は `As` と同じように使えます

# Clearing a ComPtr

もし特定のComPtrから参照を解放したい場合は、 `Reset()` を使います。これはComPtrにnullptrをセットし以前の参照を解放します。

```cpp
ComPtr<ID3D11Debug> d3dDebug;
...
d3dDebug.Reset();
```

> `d3dDebug = nullptr;` は同じ処理ですが、`Reset`の方が少し明瞭です。

# Checking for null
多くのスマートポインタにように、`operator bool` があります。ComPtrのnullチェックに使用できます。

```cpp
if(!id3dDebug)
    // d3dDebug is currently set to nullptr
    ...
    assert(d3dDebug); //trigger error in debug builds if d3dDebug is set to null
```

# Constructing, assigning, and copying ComPtr

ComPtrを未処理のポインタか別のComPtrのコピーコンストラクタに渡す場合、参照カウンタが増加することを覚えておいてください。これは元の未処理ポインタかComPtrの `Relese` が呼ばれるまで続くと想定されます。また、新設コピーは `Release` が呼ばれます。

もし未処理のポインタを参照カウンタ変更させずにComPtrに渡したい場合、`Attach` を使います。

もしあるComPtrが所有しているポインタを別のComPtrに参照カウンタ変更させずに別のComPtrに渡したい場合（つまり、所有権を変更したい場合）は、元のComPtrで`Detach`を使ってから新しいポインタに `Attach` する必要があります。あるいは、 `Swap` を使って同じことができます。このとき、譲渡先のComPtrはnullである必要があります。

ComPtrはmoveコンストラクタとアサインオペレーターを持っており、両者とも `Swap` より効率的です。

> `&`, `GetAddressOf`, `ReleaseAndGetAddressOf` を使用したときは参照カウントは変更されません。通常、既に増加した参照カウントがコンテキストで使用されるためです。


# IUnknown methods

ComPtrはIUnknownの基礎的なメソッド `AddRef`, `Release`, `QueryInterface` を隠すため、いくつかの長所を持ちます。代わりに様々なComPtrの機能を使用して同じ効果を達成する必要があります。

# Platform notes

過半数のWindows Runtime Template Liblary(WRL) はウィンドウズストアとUWPプラットフォームで導入された新しいWinRt形式のAPIを簡単に使用できるようにすることを目的としています。純粋なC++テンプレートライブラリであり、C++/CX拡張を利用しません。これらはC++のWinRT APIを使用する別の方法です。しかし、この2つを簡単に組み合わせて使用することができ、ほとんどのC++/CXプログラムがDirect3DのようなWinRTでないCOMオブジェクトを管理するため、少なくとも`Microsoft::WRL::ComPtr`を使用します。

WRLは純粋なC++テンプレートライブラリであるため、Windows 8.x, Windows10 SDK 以上の、特定のプラットフォームのサポート要件はありません。したがって、Windows Vista, Windows 7, Windows 8.x, Windows 10, Windows Store, Windows Phone, Xbox One, universal Windows アプリケーション用にビルドしたデスクトップアプリケーションで自由に使用できます。

# Remark

もともと非ATLオプションとして意図されていた、古いVisual Studioポインタークラスである `_com_ptr_t` を使用することは推奨されていません。

もし[C++/WinRT projections](https://github.com/Microsoft/cppwinrt)を使用する場合、 `winrt::com_ptr` を `Microsoft::WRL::ComPtr`の代わりに使用することもできます。

WRLは管理されたC++(`/clr`)プロジェクトをサポートしません。この場合、ATLの `CComPtr` を利用し、`operator&`の動作の違いを念頭に置いてください。



## 参考
https://github.com/Microsoft/DirectXTK/wiki/ComPtr
https://msdn.microsoft.com/ja-jp/library/br244983.aspx