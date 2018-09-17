#ComPtr
`Microsoft::WRL::ComPtr`はCOMオブジェクトのためのC++スマートポインタテンプレートです。COMはWindows Runtime(WinRT)のC++プログラミングに広く使われています。Win32デスクトップアプリケーションでも動作します。ATLの`CComPtr`に似た作りですが、いくつかの使いやすい改良が加えられています。`Microsoft::WRL::ComPtr`はWindows 8.x SDKとWindows 10 SDKに含まれており、これはATLとは違い、ExpressバージョンのVisualStudioで使用できます。_DirectX Tool Kit_にてCOM参照回数の管理のために広く使われています。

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

>もし、なぜ`.get()`と`.Get()`を使用してスマートポインタから通常のポインタへ変換する必要があるのかを知りたい場合は[この投稿](https://herbsutter.com/2012/06/21/reader-qa-why-dont-modern-smart-pointers-implicitly-convert-to/)を参照してください


## 参考
https://github.com/Microsoft/DirectXTK/wiki/ComPtr
https://msdn.microsoft.com/ja-jp/library/br244983.aspx