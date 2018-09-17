# C++

## スマートポインタ

### スマートポインタとは
C++ でメモリの動的確保を行う場合は`new`、確保したメモリを開放する場合は`delete`を使います。しかし、`new`によって確保したメモリを開放し忘れると「メモリリーク」が起きてしまいます。また、`new`していないポインタに対する`delete`、`delete`したメモリにさらに`delete`する操作は未定義です。  
このように、メモリの管理は不具合の温床になりやすい部分です。こうした不具合を避けるため、**確保したメモリを自動で開放してくれるクラス**が考え出されました。それが**スマートポインタ**です。スマートポインタを介してメモリを扱うことで、メモリの解放忘れなどの不具合を回避しやすくなります。

### スマートポインタの仕組み
スマートポインタは**メモリの所有権**という考えのもとに成り立っています。これは「特定のメモリに対してアクセスする権利と開放する義務」のことです。所有権をもつスマートポインタを通じてでないとメモリにアクセスできませんし、メモリ解放もできません。  
所有権をもつスマートポインタが全て破棄されれば、そのメモリは誰からも使用されていないことが保証できます。そこでスマートポインタは*デストラクタを用いて所有権を持つメモリが不要になる瞬間を判断し、解放を自動的に行います*。わずかな例外はありますが、生成されたオブジェクトは破棄される際に必ずデストラクタが呼ばれるため、メモリの解放忘れを回避することができます。

### スマートポインタの種類
C++11 では以下の3つのスマートポインタクラスが存在します。

* `unique_ptr<T>`
* `shared_ptr<T>`
* `weak_ptr<T>`

## std::unique_ptr<T>

`unique_ptr<T>`はあるめもりに対する所有権を持つスマートポインタがただ一つであるということを保証するスマートポインタです。以下のような特徴があります。

* あるメモリの所有権をもつ`unique_ptr<T>`は唯一つのみ
* `コピーができない`。代わりにムーブによって所有権を移動させることができる。
* 通常のポインタと遜色のない処理速度
* 配列を扱うことができる
* `deleter`を指定することができる

### deleter
`unique_ptr`はテンプレート第二引数に`deleter`を指定することができます。

```cpp
#include<memory>
#include"memory_from_storage.hpp"
//free_int_from_storageを使ってメモリを開放する関数オブジェクトを定義する。
struct deleter_for_storage{
   void operator()(int* ptr_){
      free_int_from_sotrage(ptr_);
   }
};
int main(){
   //テンプレート第二引数で、deleterを指定する
   std::unique_ptr<int, deleter_for_storage> ptr(malloc_int_from_storage());

   //deleteではなく、free_int_from_storageがメモリ解放の際に呼ばれる。
   return 0;
}
```

### 使い方
#### 所有権を委ねる
コンストラクタで所有権を委ねるか、`reset(pointer)`を使います。C++14以降であれば`make_unique<T>`を使って作成することができます。

```cpp
//コンストラクタの引数として、動的確保したメモリのアドレスを指定
std::unique_ptr<int> ptr(new int(10));

//reset関数を使って、後から代入することもできる
std::unique_ptr<int> ptr2;
ptr2.reset(new int(10));

//C++14以降であれば、make_unique関数を使うこともできる
std::unique_ptr<int> ptr3=std::make_unique<int>(10);
```

#### ムーブ
所有権を移動させる場合はムーブを使います

```cpp
std::unique_ptr<int> ptr(new int(10));

//コピーコンストラクタや、コピー代入演算子はエラー
//std::unique_ptr<int> ptr2(ptr); //===ERROR===
std::unique_ptr<int> ptr3;
//ptr3=ptr;   //===ERROR===

//ムーブコンストラクタや、ムーブ代入演算子はOK
//この時、所有権が移動する
std::unique_ptr<int> ptr4(std::move(ptr)); //ok ptrの所有権がptr4に移動する
std::unique_ptr<int> ptr5;
ptr5=std::move(ptr4);   //ok ptr4の所有権がptr5に移動する
```

#### メモリの解放
メモリの解放はデストラクタか`reset()`を使います。
```cpp
{
   std::unique_ptr<int> ptr(new int(10));
}//ここで（スコープを抜けたため）ptrのディストラクタが呼ばれ、自動的に解放される

//引数なしやnullptrを引数としてreset関数を呼んでも、明示的に解放できる
std::unique_ptr<int> ptr2(new int(10));
ptr2.reset();
```

#### メモリ所有権の確認
メモリの所有権を確認する場合は`operator bool()`を使います。所有権を保持している場合はtrue、保持していない場合はfalseを返します。

```cpp
std::unique_ptr<int> ptr;
//メモリの所有権を保持しているかどうかは、boolの文脈で使用することで判定できる
//所有していれば、trueを返す
if(ptr){
   //---所有しているときの処理---
}

//bool変数への代入でも、所有権の有無を取得可能
bool CanAccess=ptr;
```

#### 所有しているポインタにアクセスする
通常のポインタと同様、`operator*()`や`operator->()`が利用できます

```cpp
std::unique_ptr<std::string> pStr(new std::string("test"));

//operator*()でstring型を参照
// "test" と表示される
std::cout<<*pStr<<std::endl;        

//operator->()で、string型のsize関数を呼び出せる
unsigned int StrSize = pStr->size();  
```

#### ポインタの取得
ポインタを取得したい場合は`get()`または`release()`を使用します。`get()`はポインタを取得するだけで所有権の破棄は行いません。`release()`は所有権の破棄を行うため、メモリの解放を明示的に行う必要があります。

```cpp
//通常のポインタがほしい時には、get関数を使う。
//ポインタの所有権はunique_ptrが保持し続ける
int* pint;
pint = ptr.get();

//所有権自体を放棄する場合は、release関数を使う
//この場合、メモリの開放自体は自分で行う必要がある
pint = ptr.release();
delete pint;
```

## shared_ptr<T>

`shared_ptr<T>`はメモリの所有権を複数のスマートポインタで共有できるようにしたものです。  
`shared_ptr<T>`は、所有権を持つポインタの数を記録するカウンタを持っています。所有権を持つ`shared_ptr<T>`がコピーされると、内部でカウンタがインクリメントされ、デストラクタや明示的開放時にデクリメントされます。すべての所有者がいなくなるとカウンタがゼロとなり、メモリが解放されます。

`shared_ptr`は以下のような特徴を持っています。
* あるメモリの所有権を複数の`shared_ptr<T>`で共有することができる
* メモリの解放は、所有権を持っているすべての`shared_ptr<T>`が破棄された際に実行される
* **コピーもムーブも可能**
* 内部でカウンタを利用しているため、通常のポインタよりやや処理速度で劣る
* 配列を扱うことができる。
  * ただし、明示的に`deleter`を指定する必要がある

### 使い方
ほとんど`unique_ptr<T>`と同じですが、特に注意する点のみ書き出していきます。

#### 所有権を委ねる

`unique_ptr<T>`と同様にコンストラクタか`reset(pointer)`を使用します。ただし、`shared_ptr<T>`の場合は自身のカウンタも動的にメモリ確保する必要があるため、これらの**メモリ確保を同時に行うことのできる`make_shared<T>(args...)`を使用すべきです。**

```cpp
//コンストラクタや、reset関数を使ってのメモリ割り当てが可能
std::shared_ptr<int> ptr(new int(10));
std::shared_ptr<int> ptr2;
ptr2.reset(new int(10));

//make_shared関数を使うと、効率よくメモリを確保できる（C++11から使える）
std::shared_ptr<int> ptr3=std::make_shared<int>(10);

//複数の引数を持つコンストラクタも、make_sharedから呼び出せる
typedef std::pair<int,double> int_double_t;
std::shared_ptr<int_double_t> ptr4=std::make_shared<int_double_t>(10,0.4);
```

### 循環参照
`shared_ptr<T>`は複数のスマートポインタが同じポインタの所有権を有することができる反面、**循環参照**と呼ばれるメモリリークを発生させる可能性があります。

```cpp
#include<memory>
class hoge{
public:
   std::shared_ptr<hoge> ptr;
};
int main(){
   std::shared_ptr<hoge> pHoge1=std::make_shared<hoge>();
   std::shared_ptr<hoge> pHoge2=std::make_shared<hoge>();

   //Hoge1のメンバ変数で、pHoge2を参照する
   pHoge1->ptr=pHoge2;
   //Hoge2のメンバ変数で、pHoge1を参照する
   pHpge2->ptr=pHoge1;

   return 0;
}//shared_ptrのディストラクタが呼ばれるのに、確保した二つのhogeが解放されない。
```

`pHoge1`・`pHoge2`が指すメモリに確保された`Hoge`をそれぞれHoge1、Hoge2とします。  
`pHoge1`のデストラクタが呼ばれると、Hoge1の所有権を破棄します。しかし、Hoge1の所有権はHoge2.ptrが持っているので、Hoge1は解放されません。  
`pHoge2`のデストラクタが呼ばれると、Hoge2の所有権を破棄します。しかし、Hoge2の所有権はHoge1.ptrが持っているのでHoge2は解放されません。  
結果、Hoge1・Hoge2はずっと解放されず、メモリリークとなります。


## weak_ptr


https://qiita.com/hmito/items/db3b14917120b285112f
https://cpprefjp.github.io/reference/memory/unique_ptr.html