#3. オブジェクト

KVSでは、描画の対象となるデータはオブジェクト（object）と呼ばれ、幾何オブジェクト（geometric object）と３次元空間中に分布する数値データを表すボリュームオブジェクト（volumetric object）に大別されます。

幾何オブジェクトは、点・線分・面（ポリゴン）からなるデータであり、OpenGLやDirect Xといった一般的なグラフィックスライブラリで、基本的な描画要素として標準的にサポートされています。KVSでは、点オブジェクト（point object）、線分オブジェクト（line object）、ポリゴンオブジェクト（polygon object）をつかってそれらのデータ構造を表現することが可能です。

ボリュームオブジェクトは、３次元空間中に離散的に分布する数値データとして表現されます。そして、３次元空間は、多くの場合、格子（要素）と呼ばれる小立体に分割され、数値データは格子の頂点（節点）で定義されています。KVSでは、表現することのできる３次元空間の複雑度に応じて、格子を構造格子と非構造格子に分類し、それぞれ構造格子型ボリュームオブジェクト（structured volume object）と非構造格子型ボリュームオブジェクト（unstructured volume object）として表現しています。

![KVS Object](https://lh3.googleusercontent.com/_X4cB5gzzR7o/TdKMhGy0fuI/AAAAAAAAAC0/wTL77ongyZI/s800/KVSObjects.png)

ここでは、KVSで実装されている各オブジェクトのデータ構造とその取り扱い方について説明します。

+ [点オブジェクト](Point Object)
+ [線分オブジェクト](#32-線分オブジェクト)
+ [ポリゴンオブジェクト](#33-ポリゴンオブジェクト)
+ [構造格子型ボリュームオブジェクト](#34-構造格子型ボリュームオブジェクト)
+ [非構造格子型ボリュームオブジェクト](#35-非構造格子型ボリュームオブジェクト)

##3.1 点オブジェクト

点オブジェクトは、幾何形状を構成する最も基本的な描画要素です。数学的には、点は大きさ・面積・長さを持たない無限に小さい要素として定義されていますが、コンピュータグラフィックスにおいては、通常、ディスプレイで表示可能な最小単位（ピクセル）が有限であるため、点は有限の大きさを持ちます。

###3.1.1 データ構造

KVSでは、点オブジェクトは以下のような情報から構成されています。

<dl>
<dt>座標</dt>
<dd>点の位置を表します。3 次元の場合、x,y,zの値を持つ。複数の点を表す場合は、x,y,z値を点の数だけ並べて１次元配列として定義します。</dd>
<dt>色（カラー）</dt>
<dd>点の色を表します。一般的には、赤,緑,青の値（RGB値）を持ちます。それぞれの値は、256 階調の整数値で表現されることが多く、プログラム上ではunsigned char 型として定義されます。複数の点に対して個別に色を設定する場合、座標データと同様に、点の数だけRGB値を並べて１次元配列として定義します。</dd>
<dt>法線ベクトル</dt>
<dd>点の法線を表します。３次元の場合、x,y,zの各成分の値を持ちます。座標データと同様に、複数の点に対してベクトルのx,y,z成分を並べて指定します。法線ベクトルを指定しない場合、描画の際にシェーディング処理が無効となります。</dd>
<dt>大きさ（サイズ）</dt>
<dd>点の大きさを表します。大きさを指定しない場合は1となります。単位はピクセル（画素）です。</dd>
</dl>

###3.1.2 kvs::PointObjectクラス

KVSでは、点オブジェクトはkvs::PointObjectクラスとして実装されています。以下では、kvs::PointObjectクラスの主なメソッドについて説明します。

---

```cpp
const kvs::ValueArray<kvs::Real32>& coords()
```
**機能**<br>
点の座標値の配列を返す。

**戻り値**<br>
32ビット実数型の座標値の配列クラス

---

```cpp
const kvs::ValueArray<kvs::UInt8>& colors()
```
**機能**<br>
点のカラー値の配列を返す。

**戻り値**<br>
8ビット符号なし整数型のカラー値の配列クラス

---

```cpp
const kvs::ValueArray<kvs::Real32>& normals()
```
**機能**<br>
点の法線ベクトルの配列を返す。

**戻り値**<br>
32ビット実数型の法線ベクトルの配列クラス

---

```cpp
const kvs::ValueArray<kvs::Real32>& sizes()
```
**機能**<br>
点の大きさの配列を返す。

**戻り値**<br>
32ビット実数型の点の大きさの配列クラス

---

```cpp
size_t numberOfVertices()
```
**機能**<br>
点の数を返す。

**戻り値**<br>
点の数

---

```cpp
size_t numberOfColors()
```
**機能**<br>
カラー値の数を返す。

**戻り値**<br>
カラー値の数。１の場合、すべての点が同一色であることを示す。

---

```cpp
size_t numberOfNormals()
```
**機能**<br>
法線ベクトルの数を返す。

**戻り値**<br>
法線ベクトルの数

---

```cpp
size_t numberOfSizes()
```
**機能**<br>
サイズ値の数を返す。

**戻り値**<br>
サイズ値の数。１の場合、すべての点が同一サイズであることを示す。

---

```cpp
const kvs::Vector3f coord( const size_t index ) const
```
**機能**<br>
指定されたインデックス番号の点の座標値を返す。

**引数**<br>
index　点のインデックス番号。

**戻り値**<br>
指定されたインデックス番号の点の座標値（3次元ベクトルクラス）

---

```cpp
const kvs::RGBColor color( const size_t index ) count
```
**機能**<br>
指定されたインデックス番号の点のカラー値を返す。

**引数**<br>
index　点のインデックス番号。

**戻り値**<br>
指定されたインデックス番号の点のカラー値（RGBカラークラス）

---

```cpp
const kvs::Vector3f normal( const size_t index ) const
```
**機能**<br>
指定されたインデックス番号の点の法線ベクトルを返す。

**引数**<br>
index　点のインデックス番号。

**戻り値**<br>
指定されたインデックス番号の点の法線ベクトル（3次元ベクトルクラス）

---

```cpp
kvs::Real32 size( const size_t index ) const
```
**機能**<br>
指定されたインデックス番号の点のサイズを返す。

**引数**<br>
index　点のインデックス番号。

**戻り値**<br>
指定されたインデックス番号の点のサイズ

---

```cpp
void setCoords( const kvs::ValueArray<kvs::Real32>& coords )
```
**機能**<br>
点の座標値を設定する。設定する座標値を、x, y, zを点数分並べた配列として指定する。

**引数**<br>
coords　座標値の配列。指定する配列の型は32ビット実数型である。

---

```cpp
void setColors( const kvs::ValueArray<kvs::UInt8>& colors )
```
**機能**<br>
点のカラー値を設定する。設定するカラー値を、R, G, Bを点数分並べた配列として指定する。

**引数**<br>
colors　カラー値の配列。指定する配列の型は8ビット符号なし整数型である。

---

```cpp
void setNormals( const kvs::ValueArray<kvs::Real32>& normals )
```
**機能**<br>
点の法線ベクトルを設定する。設定する法線ベクトルを、x, y, zを点数分並べた配列として指定する。

**引数**<br>
normals　法線ベクトルの配列。指定する配列の型は32ビット実数型である。

---

```cpp
void setSizes( const kvs::ValueArray<kvs::Real32>& sizes )
```
**機能**<br>
点のサイズを設定する。設定する点のサイズを、それを点数分並べた配列として指定する。

**引数**<br>
sizes　サイズ値の配列。指定する配列の型は32ビット実数型である。

---

###3.1.3 作成例

点オブジェクトを作成し、それを描画するサンプルコードを以下に示します。例では、CreatePointObject関数で点オブジェクトを生成しています。

```cpp
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/PointObject>

// 点の数
const size_t N = 4;

// 座標値配列の定義
kvs::Real32 CoordArray[ N * 3 ] = {
    1.0, 0.0, 2.0,  // 点0の座標 (1.0, 0.0, 2.0)
    2.0, 0.0, 2.0,  // 点1の座標 (2.0, 0.0, 2.0)
    1.5, 0.8, 1.7,  // 点2の座標 (1.5, 0.8, 1.7)
    1.5, 0.0, 1.1   // 点3の座標 (1.5, 0.0, 1.1)
};

// カラー値配列の定義
kvs::UInt8 ColorArray[ N * 3 ] = {
    255,   0,   0,  // 点0の色 赤(255,   0,   0)
      0, 255,   0,  // 点1の色 緑(  0, 255,   0)
      0,   0, 255,  // 点2の色 青(  0,   0, 255)
    255, 255,   0   // 点3の色 黄(255, 255,   0)
};

// 点オブジェクトを生成する関数
kvs::PointObject* CreatePointObject()
{
    // KVSの配列クラス（kvs::ValueArray）にセットする。
    kvs::ValueArray<kvs::Real32> coords( CoordArray, N * 3 );
    kvs::ValueArray<kvs::UInt8> colors( ColorArray, N * 3 );

    // 点オブジェクトを生成する。
    kvs::PointObject* object = new kvs::PointObject();
    object->setCoords( coords );
    object->setColors( colors );
    object->setSize( 10 );

    // 生成した点オブジェクトのポインタを返す。
    return object;
}

// メイン関数
int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    // 点オブジェクトの生成
    kvs::PointObject* object = CreatePointObject();

    kvs::glut::Screen screen( &app );
    screen.setTitle( "Point Object" );
    screen.registerObject( object );
    screen.show();

    return app.run();
}
```

##3.2 線分オブジェクト

線分オブジェクトは、点を接続することによって表現することが可能なため、 先に説明した点オブジェクトの情報に加え、点の接続情報を持ちます。

###3.2.1 データ構造

KVSでは、線分オブジェクトは以下のような情報から構成されています。

<dl>
<dt>線分タイプ</dt>
<dd>線分の種類を表します。KVSでは、線分データは、接続情報の指定方法により以下の4種類の線分を表現できます。</dd>

<ul>
<li><b>線分（strip）</b>　頂点番号を指定しない場合、頂点を順番に接続して折れ線を表現します。</li>
<li><b>一本線（uniline）</b>　通る頂点のみを指定し、指定された点を順に接続して折れ線を表現します。</li>
<li><b>複数線（polyline）</b>　始点と終点を複数指定することで、複数の折れ線を表現します。始点と終点の間にある頂点を順に接続します。</li>
<li><b>分割線（segment line）</b>　始点と終点を複数指定することで、複数の直線を表現します。始点と終点を直線的に接続します。</li>
</ul>

<dt>座標</dt>
<dd>線分を構成する点の座標を表します。点データと同様に、x, y, z値を並べて定義します。このとき、並べられた順に通し番号（頂点番号）が付けられます。</dd>

<dt>色（カラー）</dt>
<dd>線分または点の色を表します。線分を構成する点に対して色を指定した場合、その指定された色から線形補間された色が線分の色となります。</dd>

<dt>法線ベクトル</dt>
<dd>頂点の法線を表します。線分を構成する頂点に対して、ベクトルのx, y, z成分を並べて指定します。指定しない場合、シェーディング処理が無効となります。</dd>

<dt>太さ（サイズ）</dt>
<dd>線分の太さを表します。太さを指定しない場合は1となります。単位はピクセル（画素）です。</dd>

<dt>接続情報</dt>
<dd>線分を構成する頂点番号を表します。このとき、座標値を設定する際に付与される通し番号を適切に指定しなくてはいけません。</dd>
</dl>

###3.2.2 kvs::LineObjectクラス

KVSでは、線分オブジェクトはkvs::LineObjectクラスとして実装されています。以下では、kvs::LineObjectクラスの主なメソッドについて説明します。

---

```cpp
const kvs::ValueArray<kvs::Real32>& coords()
```
**機能**<br>
点の座標値の配列を返す。

**戻り値**<br>
32ビット実数型の座標値の配列クラス

---

```cpp
const kvs::ValueArray<kvs::UInt8>& colors()
```
**機能**<br>
点または線分のカラー値の配列を返す。

**戻り値**<br>
8ビット符号なし整数型のカラー値の配列クラス

---

```cpp
const kvs::ValueArray<kvs::Real32>& normals()
```
**機能**<br>
点の法線ベクトルの配列を返す。

**戻り値**<br>
32ビット実数型の法線ベクトルの配列クラス

---

```cpp
const kvs::ValueArray<kvs::Real32>& sizes()
```
**機能**<br>
線分の太さの配列を返す。

**戻り値**<br>
32ビット実数型の線の太さの配列クラス

---

```cpp
const kvs::ValueArray<kvs::UInt32>& connections()
```
**機能**<br>
接続情報の配列（頂点番号の配列）を返す。

**戻り値**<br>
32ビット符号なし整数型の接続情報の配列クラス

---

```cpp
size_t numberOfVertices()
```
**機能**<br>
点の数を返す。

**戻り値**<br>
点の数

---

```cpp
size_t numberOfColors()
```
**機能**<br>
カラー値の数を返す。

**戻り値**<br>
点または線分のカラー値の数。１の場合、すべての線分が同一色であることを示す。

---

```cpp
size_t numberOfNormals()
```
**機能**<br>
法線ベクトルの数を返す。

**戻り値**<br>
法線ベクトルの数

---

```cpp
size_t numberOfSizes()
```
**機能**<br>
線分のサイズ値の数を返す。

**戻り値**<br>
線分のサイズ値の数。１の場合、すべての線分が同一サイズであることを示す。

---

```cpp
size_t numberOfConnections()
```
**機能**<br>
接続情報（頂点番号）の数を返す。

**戻り値**<br>
接続情報の数

---

```cpp
LineType lineType() const
```
**機能**<br>
線分の種類を返す。

**戻り値**<br>
以下のいずれかの値を返す。
 * kvs::LineObject::Strip ... 線分
 * kvs::LineObject::Uniline ... 一本線
 * kvs::LineObject::Polyline ... 複数線
 * kvs::LineObject::Segment ... 分割線
 * kvs::LineObject::UnknownLineType ... その他

---

```cpp
ColorType colorType() const
```
**機能**<br>
線分の色づけの種類を返す。

**戻り値**<br>
以下のいずれかの値を返す。
 * kvs::LineObject::VertexColor ... 点ごとに色付け
 * kvs::LineObject::LineColor ... 線分ごとに色付け
 * kvs::LineObject::UnknownColorType ... その他

---

```cpp
const kvs::Vector3f coord( const size_t index ) const
```
**機能**<br>
指定されたインデックス番号の点の座標値を返す。

**引数**<br>
index　点のインデックス番号。

**戻り値**<br>
指定されたインデックス番号の点の座標値（3次元ベクトルクラス）

---

```cpp
const kvs::RGBColor color( const size_t index ) count
```
**機能**<br>
指定されたインデックス番号の線分または点のカラー値を返す。

**引数**<br>
index　線分または点のインデックス番号。

**戻り値**<br>
格納されている線分オブジェクトの色付けの種類がLineColorの場合、指定されるインデックス番号の線分のカラー値（RGBカラークラス）。VertexColorの場合、指定されるインデックス番号の点のカラー値。

---

```cpp
const kvs::Vector3f normal( const size_t index ) const
```
**機能**<br>
指定されたインデックス番号の点の法線ベクトルを返す。

**引数**<br>
index　点のインデックス番号。

**戻り値**
指定されたインデックス番号の点の法線ベクトル（3次元ベクトルクラス）

---

```cpp
kvs::Real32 size( const size_t index ) const
```
**機能**<br>
指定されたインデックス番号の線分のサイズを返す。

**引数**<br>
index　線分のインデックス番号。

**戻り値**<br>
指定されたインデックス番号の線分のサイズ

---

```cpp
const kvs::Vector2ui connection( const size_t index ) const
```
**機能**<br>
指定されたインデックス番号の線分を構成する頂点番号を返す。

**引数**<br>
index　線分のインデックス番号。

**戻り値**<br>
指定されたインデックス番号の線分を構成する頂点番号（2次元ベクトルクラス）

---

```cpp
void setCoords( const kvs::ValueArray<kvs::Real32>& coords )
```
**機能**<br>
点の座標値を設定する。設定する座標値を、x, y, zを点数分並べた配列として指定する。

**引数**<br>
coords　点の座標値の配列。指定する配列の型は32ビット実数型である。

---

```cpp
void setColors( const kvs::ValueArray<kvs::UInt8>& colors )
```
**機能**<br>
線分または点のカラー値を設定する。設定するカラー値を、R, G, Bを点数分並べた配列として指定する。

**引数**<br>
colors　線分または点のカラー値の配列。指定する配列の型は8ビット符号なし整数型である。

---

```cpp
void setNormals( const kvs::ValueArray<kvs::Real32>& normals )
```
**機能**<br>
点の法線ベクトルを設定する。設定する法線ベクトルを、x, y, zを点数分並べた配列として指定する。

**引数**<br>
normals　法線ベクトルの配列。指定する配列の型は32ビット実数型である。

---

```cpp
void setSizes( const kvs::ValueArray<kvs::Real32>& sizes )
```
**機能**<br>
点のサイズを設定する。設定するサイズ値を、それを点数分並べた配列として指定する。

**引数**<br>
sizes　点のサイズ値の配列。指定する配列の型はfloat型である。

---

```cpp
void setConnections( const kvs::ValueArray<kvs::UInt32>& connections )
```
**機能**<br>
点の接続情報を設定する。

**引数**<br>
normals　接続情報の配列。指定する配列の型は32ビット符号なし整数型である。

---

```cpp
void setLineType( const LineType line_type )
```
**機能**<br>
線分の種類を設定する。

**引数**<br>
line_type　線分の種類。以下のいずれかの値を指定する。
 * kvs::LineObject::Strip ... 線分
 * kvs::LineObject::Uniline ... 一本線
 * kvs::LineObject::Polyline ... 複数線
 * kvs::LineObject::Segment ... 分割線

---

```cpp
void setColorType( const ColorType color_type )
```
**機能**<br>
線分の色づけの種類を設定する。

**引数**<br>
color_type　線分の色づけの種類。以下のいずれかの値を指定する。
 * kvs::LineObject::VertexColor ... 点ごとに色付け
 * kvs::LineObject::LineColor ... 線分ごとに色付け

---

###3.2.3 作成例

線分オブジェクトを作成し、それを描画するサンプルコードを以下に示します。例では、!CreateLineObject関数で線分オブジェクトを生成しています。

```cpp
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/LineObject>

// 点の数
const size_t N = 4;

// 線分の数
const size_t L = 6;

// 座標値配列の定義
kvs::Real32 CoordArray[ N * 3 ] = {
    1.0, 0.0, 2.0,  // 点0の座標 (1.0, 0.0, 2.0)
    2.0, 0.0, 2.0,  // 点1の座標 (2.0, 0.0, 2.0)
    1.5, 0.8, 1.7,  // 点2の座標 (1.5, 0.8, 1.7)
    1.5, 0.0, 1.1   // 点3の座標 (1.5, 0.0, 1.1)
};

// カラー値配列の定義
kvs::UInt8 ColorArray[ N * 3 ] = {
    255,   0,   0,  // 点0の色 赤(255,   0,   0)
      0, 255,   0,  // 点1の色 緑(  0, 255,   0)
      0,   0, 255,  // 点2の色 青(  0,   0, 255)
    255, 255,   0   // 点3の色 黄(255, 255,   0)
};

// 接続情報配列の定義
kvs::UInt32 ConnectionArray[ L * 2 ] = {
    0, 1,  // 点0と点1を接続
    1, 2,  // 点1と点2を接続
    2, 0,  // 点2と点0を接続
    3, 0,  // 点3と点0を接続
    3, 1,  // 点3と点1を接続
    3, 2   // 点3と点2を接続
};

// 線分オブジェクトを生成する関数
kvs::LineObject* CreateLineObject()
{
    // KVSの配列クラス（kvs::ValueArray）にセットする。
    kvs::ValueArray<kvs::Real32> coords( CoordArray, N * 3 );
    kvs::ValueArray<kvs::UInt8> colors( ColorArray, N * 3 );
    kvs::ValueArray<kvs::UInt32> connections( ConnectionArray, L * 2 );

    // 線分オブジェクトを生成する。
    kvs::LineObject* object = new kvs::LineObject();
    object->setCoords( coords );
    object->setColors( colors );
    object->setConnections( connections );
    object->setSize( 10 );
    object->setLineType( kvs::LineObject::Segment );
    object->setColorType( kvs::LineObject::VertexColor );

    // 生成した線分オブジェクトのポインタを返す。
    return object;
}

// メイン関数
int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    // 線分オブジェクトの生成
    kvs::LineObject* object = CreateLineObject();

    kvs::glut::Screen screen( &app );
    screen.setTitle( "Line Object" );
    screen.registerObject( object );
    screen.show();

    return app.run();
}
```

##3.3 ポリゴンオブジェクト

ポリゴンオブジェクトは、複数の稜線（エッジ）からなる平面上の多角形（ポリゴン）を組み合わせて表現されます。通常、ポリゴンオブジェクトを構成する多角形には、三角形や四角形が用いられます。

###3.3.1 データ構造

KVSでは、ポリゴンオブジェクトは以下のような情報から構成されています。

<dl>
<dt>ポリゴンタイプ</dt>
<dd>ポリゴンの種類を表します。KVSでは、ポリゴンを三角形または四角形で表現することができます。</dd>

<ul>
<li><b>三角形（triangle）</b>　3つの頂点番号を1セットとして、指定された順に頂点を接続して三角形を表現します。</li>
<li><b>四角形（quadrangle）</b>　4つの頂点番号を1セットとして、指定された順に頂点を接続して四角形を表現します。</li>
</ul>

<dt>座標</dt>
<dd>ポリゴンを構成する点の座標を表します。点データと同様に、x, y, z値を並べて定義します。このとき、並べられた順に通し番号（頂点番号）が付けられます。</dd>

<dt>色（カラー）</dt>
<dd>ポリゴンまたは点の色を表します。ポリゴンを構成する点に対して色を指定した場合、その指定された色から線形補間された色がポリゴンの色となります。</dd>

<dt>法線ベクトル</dt>
<dd>ポリゴンまたは点の法線ベクトルを表します。ポリゴンまたは点に対して、ベクトルのx, y, z成分を並べて指定します。指定しない場合、シェーディング処理が無効となります。点を共有するポリゴンの法線ベクトルを平均することによって、点に対して法線ベクトルを定義することができ、ポリゴンの境界での不連続性が目立たず滑らかなポリゴンを描画することができます。</dd>

<dt>接続情報</dt>
<dd>ポリゴンを構成する頂点番号を表します。線分オブジェクトと同様、座標値を設定する際に付与される通し番号を指定しなくてはいけません。</dd>
</dl>

###3.3.2 kvs::PolygonObjectクラス

KVSでは、ポリゴンオブジェクトはkvs::PolygonObjectクラスとして実装されています。以下では、kvs::PolygonObjectクラスの主なメソッドについて説明します。

---

```cpp
const kvs::ValueArray<kvs::Real32>& coords()
```
**機能**<br>
点の座標値の配列を返す。

**戻り値**<br>
32ビット実数型の座標値の配列クラス

---

```cpp
const kvs::ValueArray<kvs::UInt8>& colors()
```
**機能**<br>
点またはポリゴンのカラー値の配列を返す。

**戻り値**<br>
8ビット符号なし整数型のカラー値の配列クラス

---

```cpp
const kvs::ValueArray<kvs::Real32>& normals()
```
**機能**<br>
点またはポリゴンの法線ベクトルの配列を返す。

**戻り値**<br>
32ビット実数型の法線ベクトルの配列クラス

---

```cpp
const kvs::ValueArray<kvs::UInt32>& connections()
```
**機能**<br>
接続情報の配列（頂点番号の配列）を返す。

**戻り値**<br>
32ビット符号なし整数型の接続情報の配列クラス

---

```cpp
size_t numberOfVertices()
```
**機能**<br>
点の数を返す。

**戻り値**<br>
点の数

---

```cpp
size_t numberOfColors()
```
**機能**<br>
カラー値の数を返す。

**戻り値**<br>
点またはポリゴンのカラー値の数。１の場合、すべてのポリゴンが同一色であることを示す。

---

```cpp
size_t numberOfNormals()
```
**機能**<br>
法線ベクトルの数を返す。

**戻り値**<br>
点またはポリゴンの法線ベクトルの数

---

```cpp
size_t numberOfConnections()
```
**機能**<br>
接続情報（頂点番号）の数を返す。

**戻り値**<br>
接続情報の数

---

```cpp
PolygonType polygonType() const
```
**機能**<br>
ポリゴンの種類を返す。

**戻り値**<br>
以下のいずれかの値を返す。
 * kvs::PolygonObject::Triangle ... 三角形
 * kvs::PolygonObject::Quadrangle ... 四角形
 * kvs::PolygonObject::Tri      ... Triangleと同じ
 * kvs::PolygonObject::Quad ... Quadrangleと同じ
 * kvs::PolygonObject::UnknownPolygonType ... その他

---

```cpp
ColorType colorType() const
```
**機能**<br>
ポリゴンの色づけの種類を返す。

**戻り値**<br>
以下のいずれかの値を返す。
 * kvs::PolygonObject::VertexColor ... 点ごとに色付け
 * kvs::PolygonObject::PolygonColor ... ポリゴンごとに色付け
 * kvs::PolygonObject::UnknownColorType ... その他

---

```cpp
NormalType normalType() const
```
**機能**<br>
法線ベクトルの種類を返す。

**戻り値**<br>
以下のいずれかの値を返す。
 * kvs::PolygonObject::VertexNormal ... 点ごとに定義
 * kvs::PolygonObject::PolygonNormal ... ポリゴンごとに定義
 * kvs::PolygonObject::UnknownNormalType ... その他

---

```cpp
const kvs::Vector3f coord( const size_t index ) const
```
**機能**<br>
指定されたインデックス番号の点の座標値を返す。

**引数**<br>
index　点のインデックス番号。

**戻り値**<br>
指定されたインデックス番号の点の座標値（3次元ベクトルクラス）

---

```cpp
const kvs::RGBColor color( const size_t index ) count
```
**機能**<br>
指定されたインデックス番号の点またはポリゴンのカラー値を返す。

**引数**<br>
index　点またはポリゴンのインデックス番号。

**戻り値**<br>
ポリゴンオブジェクトの色付けの種類がPolygonColorの場合、指定されるインデックス番号のポリゴンのカラー値（RGBカラークラス）。VertexColorの場合、指定されるインデックス番号の点のカラー値。

---

```cpp
const kvs::Vector3f normal( const size_t index ) const
```
**機能**<br>
指定されたインデックス番号の点またはポリゴンの法線ベクトルを返す。

**引数**<br>
index　点またはポリゴンのインデックス番号。

**戻り値**<br>
ポリゴンオブジェクトの法線ベクトルの種類がPolygonNormalの場合、指定されるインデックス番号のポリゴンの法線ベクトル（3次元ベクトルクラス）。VertexNormalの場合、指定されるインデックス番号の点の法線ベクトル。

---

```cpp
void setCoords( const kvs::ValueArray<kvs::Real32>& coords )
```
**機能**<br>
点の座標値を設定する。設定する座標値を、x, y, zを点数分並べた配列として指定する。

**引数**<br>
coords　点の座標値の配列。指定する配列の型は32ビット実数型である。

---

```cpp
void setColors( const kvs::ValueArray<kvs::UInt8>& colors )
```
**機能**<br>
点またはポリゴンのカラー値を設定する。設定するカラー値を、R, G, Bを点数分並べた配列として指定する。

**引数**<br>
colors　点またはポリゴンのカラー値の配列。指定する配列の型は8ビット符号なし整数型である。

---

```cpp
void setNormals( const kvs::ValueArray<kvs::Real32>& normals )
```
**機能**<br>
点またはポリゴンの法線ベクトルを設定する。設定する法線ベクトルを、x, y, zを点数分並べた配列として指定する。

**引数**<br>
normals　点またはポリゴンの法線ベクトルの配列。指定する配列の型は32ビット実数型である。

---

```cpp
void setConnections( const kvs::ValueArray<kvs::UInt32>& connections )
```
**機能**<br>
点の接続情報を設定する。

**引数**<br>
normals　接続情報の配列。指定する配列の型は32ビット符号なし整数型である。

---

```cpp
void setPolygonType( const PolygonType polygon_type )
```
**機能**<br>
ポリゴンの種類を設定する。

**引数**<br>
polygon_type　ポリゴンの種類。以下のいずれかの値を指定する。
 * kvs::PolygonObject::Triangle ... 三角形
 * kvs::PolygonObject::Quadrangle ... 四角形
 * kvs::PolygonObject::Tri ... Triangleと同じ
 * kvs::PolygonObject::Quad ... Quadrangleと同じ

---

```cpp
void setColorType( const ColorType color_type )
```
**機能**<br>
ポリゴンの色づけの種類を設定する。

**引数**<br>
color_type　ポリゴンの色づけの種類。以下のいずれかの値を指定する。
 * kvs::PolygonObject::VertexColor ... 点ごとに色付け
 * kvs::PolygonObject::PolygonColor ... ポリゴンごとに色付け

---

```cpp
void setNormalType( const NormalType normal_type )
```
**機能**<br>
法線ベクトルの種類を設定する。

**引数**<br>
normal_type　法線ベクトルの種類。以下のいずれかの値を指定する。
 * kvs::PolygonObject::VertexNormal ... 点ごとに定義
 * kvs::PolygonObject::PolygonNormal ... ポリゴンごとに定義

---

###3.3.3 作成例

ポリゴンオブジェクトを作成し、それを描画するサンプルコードを以下に示します。例では、CreatePolygonObject関数でポリゴンオブジェクトを生成しています。

```cpp
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/PolygonObject>

// 点の数
const size_t N = 4;

// ポリゴンの数
const size_t P = 4;

// 座標値配列の定義
kvs::Real32 CoordArray[ N * 3 ] = {
    1.0, 0.0, 2.0,  // 点0の座標 (1.0, 0.0, 2.0)
    2.0, 0.0, 2.0,  // 点1の座標 (2.0, 0.0, 2.0)
    1.5, 0.8, 1.7,  // 点2の座標 (1.5, 0.8, 1.7)
    1.5, 0.0, 1.1   // 点3の座標 (1.5, 0.0, 1.1)
};

// カラー値配列の定義
kvs::UInt8 ColorArray[ N * 3 ] = {
    255,   0,   0,  // 点0の色 赤(255,   0,   0)
      0, 255,   0,  // 点1の色 緑(  0, 255,   0)
      0,   0, 255,  // 点2の色 青(  0,   0, 255)
    255, 255,   0   // 点3の色 黄(255, 255,   0)
};

// 法線ベクトル配列の定義
kvs::Real32 NormalArray[ N * 3 ] = {
     0.00,  0.3,  0.8,  // 点0に対する法線ベクトル
     0.00, -0.9,  0.0,  // 点1に対する法線ベクトル
     0.72,  0.3, -0.4,  // 点2に対する法線ベクトル
    -0.72,  0.3, -0.4   // 点3に対する法線ベクトル
};

// 接続情報配列の定義
kvs::UInt32 ConnectionArray[ P * 3 ] = {
    0, 1, 2,  // 点0, 1, 2を接続
    0, 3, 1,  // 点0, 3, 1を接続
    1, 3, 2,  // 点0, 3, 2を接続
    0, 2, 3   // 点0, 2, 3を接続
};

// ポリゴンオブジェクトを生成する関数
kvs::PolygonObject* CreatePolygonObject()
{
    // KVSの配列クラス（kvs::ValueArray）にセットする。
    kvs::ValueArray<kvs::Real32> coords( CoordArray, N * 3 );
    kvs::ValueArray<kvs::UInt8> colors( ColorArray, N * 3 );
    kvs::ValueArray<kvs::Real32> normals( NormalArray, N * 3 );
    kvs::ValueArray<kvs::UInt32> connections( ConnectionArray, P * 3 );

    // ポリゴンオブジェクトを生成する。
    kvs::PolygonObject* object = new kvs::PolygonObject();
    object->setCoords( coords );
    object->setColors( colors );
    object->setNormals( normals );
    object->setConnections( connections );
    object->setPolygonType( kvs::PolygonObject::Triangle );
    object->setColorType( kvs::PolygonObject::VertexColor );
    object->setNormalType( kvs::PolygonObject::VertexNormal );

    // 生成したポリゴンオブジェクトのポインタを返す。
    return object;
}

// メイン関数
int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    // ポリゴンオブジェクトの生成
    kvs::PolygonObject* object = CreatePolygonObject();

    kvs::glut::Screen screen( &app );
    screen.setTitle( "Polygon Object" );
    screen.registerObject( object );
    screen.show();

    return app.run();
}
```

##3.4 構造格子型ボリュームオブジェクト

構造格子型ボリュームオブジェクトは、各辺が座標軸に平行な直方体またはそれを歪ませた形状として表現されます。また、隣接する格子間において、境界面を除く内部の節点を共有する格子の数は8であり、格子の稜線（エッジ）を共有する格子の数は4となります。

###3.4.1 データ構造

KVSでは、構造格子型ボリュームオブジェクトは以下のような情報から構成されています。

<dl>
<dt>格子タイプ</dt>
<dd>格子の種類を表します。均一格子、直交格子または湾曲格子を指定することができます。</dd>

<ul>
<li><b>均一格子（uniform grid）</b>　格子点が直交等間隔に並ぶ形状</li>
<li><b>直交格子（rectilinear grid）</b>　各軸は直交であるが隣接する格子間隔が異なる形状</li>
<li><b>湾曲格子（curvilinear grid）</b>　直交格子と同じ接続関係を保ちそれを歪ませた形状</li>
</ul>

<dt>解像度</dt>
<dd>各軸方向の分割数を表します。</dd>

<dt>ベクトル長</dt>
<dd>数値データのベクトル長を表します。スカラ値の場合、１となります。</dd>

<dt>座標</dt>
<dd>節点の位置を表します。3次元の場合、x,y,zの値を持ちます。x, y, z座標の順でそれぞれ昇順となるように並べられその順に通し番号（節点番号）が自動的に割り振られます。均一格子の節点座標は、各座標軸上での分割数（解像度）が分かれば計算することができるため、明示的に指定する必要はありません。直交格子は、各座標軸上での分割点座標を単純に組み合わせることで得られます。湾曲格子については、直交格子を歪ませた形状であるため、全節点座標を明示的に指定する必要があります。</dd>

<dt>数値データ</dt>
<dd>節点上に定義される物理量を表します。節点番号順に並べられ、（節点数）×（ベクトル長）の１次元配列として定義します。</dd>

##3.4.2 kvs::StructuredVolumeObjectクラス

KVSでは、構造格子型ボリュームオブジェクトはkvs::StructuredVolumeObjectクラスとして実装されています。以下では、kvs::StructuredVolumeObjectクラスの主なメソッドについて説明します。

---

```cpp
const kvs::ValueArray<kvs::Real32>& coords() const
```
**機能**<br>
点の座標値の配列を返す。ただし、均一格子の場合は空である。

**戻り値**<br>
32ビット実数型（kvs::Real32型）の座標値の配列クラス

---

```cpp
const kvs::AnyValueArray& values() const
```
**機能**<br>
数値データの配列を返す。

**戻り値**<br>
動的型（kvs::AnyValue型）の数値データの配列クラス

---

```cpp
size_t veclen() const
```
**機能**<br>
数値データのベクトル長を返す。

**戻り値**<br>
数値データのベクトル長。スカラ値の場合、１を返す。

---

```cpp
const kvs::Vector3ui& resolution() const
```
**機能**<br>
各軸方向の解像度を返す。

**戻り値**<br>
各軸方向の解像度を表す３次元ベクトルクラス

---

```cpp
size_t numberOfNodes() const
```
**機能**<br>
節点数を返す。

**戻り値**<br>
節点数

---

```cpp
GridType gridType() const
```
**機能**<br>
格子の種類を返す。

**戻り値**<br>
以下のいずれかの値を返す。
 * kvs::StructuredVolumeObject::Uniform ... 均一格子
 * kvs::StructuredVolumeObject::Rectilinear ... 直交格子
 * kvs::StructuredVolumeObject::Curvilinear ... 湾曲格子
 * kvs::StructuredVolumeObject::UnknownGridType ... その他

---

```cpp
void setCoords( const kvs::ValueArray<kvs::Real32>& coords )
```
**機能**<br>
節点の座標値を設定する。均一格子の場合は、座標値を指定する必要はない。直交格子の場合は、各軸上での分割点の座標値を、x, y, zの順で並べた配列（x0, x1, …, xi, y0, y1, …. yj, z0, z1, …, zk）として指定する。湾曲格子の場合は、設定する座標値を、x, y, zを点数分並べた配列（x0, y0, z0, x1, y1, z1, …, xi, yi, zi）として指定する。

**引数**<br>
coords　節点の座標値の配列。指定する配列の型は32ビット実数型（kvs::Real32型）である。

**戻り値**<br>
なし

---

```cpp
void setValues( const kvs::AnyValueArray& values )
```
**機能**<br>
節点の数値データを設定する。節点番号順に、（節点数）×（ベクトル長）の長さの配列を指定する。

**引数**<br>
values　節点の数値データの配列。指定する配列の型は動的型（kvs::!AnyValueArray型）である。

**戻り値**<br>
なし

---

```cpp
void setVeclen( const size_t veclen )
```
**機能**<br>
数値データのベクトル長を設定する。

**引数**<br>
veclen　数値データのベクトル長

**戻り値**<br>
なし

---

```cpp
void setResolution( const kvs::Vector3ui& resolution )
```
**機能**<br>
各軸方向の解像度を設定する。

**引数**<br>
resolution　各軸方向の解像度

**戻り値**<br>
なし

---

```cpp
void setGridType( const GridType grid_type )
```
**機能**<br>
格子の種類を設定する。

**引数**<br>
grid_type　格子の種類。以下のいずれかの値を指定する。
 * kvs::StructuredVolumeObject::Uniform ... 均一格子
 * kvs::StructuredVolumeObject::Rectilinear ... 直交格子
 * kvs::StructuredVolumeObject::Curvilinear ... 湾曲格子
 * kvs::StructuredVolumeObject::UnknownGridType ... その他

**戻り値**<br>
なし

---

###3.4.3 作成例

構造格子型ボリュームオブジェクトを作成し、それをいったんポリゴンデータに変換し描画するサンプルコードを以下に示します。例では、CreateStructuredVolumeObject関数で構造格子型ボリュームオブジェクトを生成しています。

```cpp
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/StructuredVolumeObject>
#include <kvs/ExternalFaces>

// 格子の解像度
const size_t dimx = 3;
const size_t dimy = 3;
const size_t dimz = 3;

// 数値データのベクトル長
const size_t veclen = 1;

// 数値データ
kvs::UInt8 ValueArray[ dimx * dimy * dimz * veclen ] = {
     0,  10,   0,
    50, 255, 200,
     0, 100,   0,

    50,   0, 150,
     0,   0,   0,
   150,   0,  50,

     0, 255, 0,
    50,  10, 50,
     0, 255, 0
};

// 構造格子型ボリュームオブジェクト（均一格子）を生成する関数
kvs::StructuredVolumeObject* CreateStructuredVolumeObject()
{
    // KVSの動的型配列クラス（kvs::AnyValueArray）にセットする。
    kvs::ValueArray<kvs::UInt8> values( ValueArray, sizeof( ValueArray ) );

    // 構造格子型ボリュームオブジェクトを生成する。
    kvs::StructuredVolumeObject* object = new kvs::StructuredVolumeObject();
    object->setGridType( kvs::StructuredVolumeObject::Uniform );
    object->setVeclen( veclen );
    object->setResolution( kvs::Vector3ui( dimx, dimy, dimz ) );
    object->setValues( kvs::AnyValueArray( values ) );

    return object;
}

// メイン関数
int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    // 構造格子型ボリュームオブジェクト（均一格子）の生成
    kvs::StructuredVolumeObject* volume = CreateStructuredVolumeObject();

    // 境界面ポリゴンの抽出
    // ※ボリュームデータをいったんポリゴンデータに変換する。
    kvs::PolygonObject* object = new kvs::ExternalFaces( volume );

    // ボリュームデータの削除
    // ※ポリゴンデータに変換したため元データを削除する。
    delete volume;

    kvs::glut::Screen screen( &app );
    screen.setTitle( "Structured Volume Object" );
    screen.registerObject( object );
    screen.show();

    return app.run();
}
```

##3.5 非構造格子型ボリュームオブジェクト

非構造格子型ボリュームオブジェクトは、隣接する格子間の関係が規則的でなく、明示的な節点番号リストおよび節点の座標データの両方を持つ必要があります。多くの場合、節点番号のリストを使って格子を表現します。3次元空間を構成する格子の形状は任意であるため、対象となる3次元空間を格子分割する上での自由度が高い点が長所です。その代わり、格子形状の種類が多いという点で、構造格子型ボリュームオブジェクトよりも、格子内部の任意点における数値データ値の補間計算に時間がかかるという点が短所となります。

###3.5.1 データ構造

KVSでは、非構造格子型ボリュームオブジェクトは以下のような情報から構成されています。

<dl>
<dt>要素タイプ</dt>
<dd>要素の種類を表します。KVSでは、四面体1次要素、四面体2次要素、六面体1次要素、六面体2次要素、ピラミッド要素を指定することができます。</dd>

<ul>
<li><b>四面体1次要素（tetrahedra）</b>　四面体の頂点に数値データが定義されています。</li>
<li><b>四面体2次要素（quadratic tetrahedra）</b>　四面体の頂点および稜線上に数値データが定義されています。</li>
<li><b>六面体１次要素（hexahedra）</b>　六面体の頂点に数値データが定義されています。</li>
<li><b>六面体2次要素（quadratic hexahedra）</b>　六面体の頂点および稜線上に数値データが定義されています。</li>
<li><b>ピラミッド要素（pyramid）</b>　ピラミッド形状の頂点に数値データが定義されています。</li>
<li><b>プリズム要素（prism）</b>　三角柱形状の頂点に数値データが定義されています。</li>
</ul>

<dt>要素数</dt>
<dd>要素の個数を表します。</dd>

<dt>節点数</dt>
<dd>節点の個数を表します。</dd>

<dt>ベクトル長</dt>
<dd>数値データのベクトル長を表します。スカラ値の場合、１となります。</dd>

<dt>座標</dt>
<dd>節点の位置を表します。3次元の場合、x,y,zの値を持ちます。このとき、並べられた順に通し番号（節点番号）が付けられます。</dd>

<dt>数値データ</dt>
<dd>節点上に定義される物理量を表します。節点番号順に並べられ、（節点数）×（ベクトル長）の１次元配列として定義します。</dd>

<dt>接続情報</dt>
<dd>要素を構成する節点番号を表します。要素タイプに応じて、節点番号を順に指定しなくてはいけません。</dd>

###3.5.2 kvs::UnstructuredVolumeObjectクラス

KVSでは、非構造格子型ボリュームオブジェクトはkvs::UnstructuredVolumeObjectクラスとして実装されています。以下では、kvs::UnstructuredVolumeObjectクラスの主なメソッドについて説明します。

---

```cpp
const kvs::ValueArray<kvs::Real32>& coords() const
```
**機能**<br>
節点の座標値の配列を返す。

**戻り値**<br>
32ビット実数型（kvs::Real32型）の座標値の配列クラス

---

```cpp
const kvs::AnyValueArray& values() const
```
**機能**<br>
数値データの配列を返す。

**戻り値**<br>
動的型（kvs::!AnyValue型）の数値データの配列クラス

---

```cpp
const kvs::ValueArray<kvs::UInt32>& connections() const
```
**機能**<br>
接続情報の配列（節点番号の配列）を返す。

**戻り値**<br>
32ビット符号なし整数型（kvs::UInt32型）の接続情報の配列クラス

---

```cpp
size_t veclen() const
```
**機能**<br>
数値データのベクトル長を返す。

**戻り値**<br>
数値データのベクトル長。スカラ値の場合、１を返す。

---

```cpp
size_t numberOfNodes() const
```
**機能**<br>
節点数を返す。

**戻り値**<br>
節点数

---

```cpp
size_t numberOfCells() const
```
**機能**<br>
要素数を返す。

**戻り値**<br>
要素数

---

```cpp
CellType cellType() const
```
**機能**<br>
要素の種類を返す。

**戻り値**<br>
以下のいずれかの値を返す。
 * kvs::UnstructuredVolumeObject::Tetrahedra ... 四面体１次要素
 * kvs::UnstructuredVolumeObject::Hexahedra     ... 六面体１次要素
 * kvs::UnstructuredVolumeObject::QuadraticTetrahedra ... 四面体２次要素
 * kvs::UnstructuredVolumeObject::QuadraticHexahedra ... 六面体２次要素
 * kvs::UnstructuredVolumeObject::Pyramid ... ピラミッド要素
 * kvs::UnstructuredVolumeObject::Prism ... プリズム要素
 * kvs::UnstructuredVolumeObject::Point ... 点要素
 * kvs::UnstructuredVolumeObject::UnknownCellType ... その他

---

```cpp
void setCoords( const kvs::ValueArray<kvs::Real32>& coords )
```
**機能**<br>
節点の座標値を設定する。設定する座標値を、x, y, zを点数分並べた配列（x0, y0, z0, x1, y1, z1, …, xi, yi, zi）として指定する。

**引数**<br>
coords　節点の座標値の配列。指定する配列の型は32ビット実数型（kvs::Real32型）である。

**戻り値**<br>
なし

---

```cpp
void setValues( const kvs::AnyValueArray& values )
```
**機能**<br>
節点の数値データを設定する。節点番号順に、（節点数）×（ベクトル長）の長さの配列を指定する。

**引数**<br>
values　節点の数値データの配列。指定する配列の型は動的型（kvs::AnyValueArray型）である。

**戻り値**<br>
なし

---

```cpp
void setConnections( const kvs::ValueArray<kvs::UInt32>& connections )
```
**機能**<br>
節点の接続情報を設定する。

**引数**<br>
normals　接続情報の配列。指定する配列の型は32ビット符号なし整数型（kvs::UInt32型）である。

**戻り値**<br>
なし

---

```cpp
void setVeclen( const size_t veclen )
```
**機能**<br>
数値データのベクトル長を設定する。

**引数**<br>
veclen　数値データのベクトル長

**戻り値**<br>
なし

---

```cpp
void setNumberOfNodes( const size_t nnodes )
```
**機能**<br>
節点数を設定する。

**引数**<br>
nnodes　節点数

**戻り値**<br>
なし

---

```cpp
void setNumberOfCells( const size_t ncells )
```
**機能**<br>
要素数を設定する。

**引数**<br>
ncells　要素数

**戻り値**<br>
なし

---

```cpp
void setCellType( const CellType cell_type )
```
**機能**<br>
要素の種類を設定する。

**引数**<br>
cell_type　要素の種類。以下のいずれかの値を指定する。
 * kvs::UnstructuredVolumeObject::Tetrahedra ... 四面体１次要素
 * kvs::UnstructuredVolumeObject::Hexahedra ... 六面体１次要素
 * kvs::UnstructuredVolumeObject::QuadraticTetrahedra ... 四面体２次要素
 * kvs::UnstructuredVolumeObject::QuadraticHexahedra ... 六面体２次要素
 * kvs::UnstructuredVolumeObject::Pyramid ... ピラミッド要素
 * kvs::UnstructuredVolumeObject::Prism ... プリズム要素
 * kvs::UnstructuredVolumeObject::Point ... 点要素
 * kvs::UnstructuredVolumeObject::UnknownCellType ... その他

**戻り値**<br>
なし

---

###3.5.3 作成例

非構造格子型ボリュームオブジェクトを作成し、それをいったんポリゴンデータに変換し描画するサンプルコードを以下に示します。例では、CreateUnstructuredVolumeObject関数で非構造格子型ボリュームオブジェクトを生成しています。

```cpp
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/UnstructuredVolumeObject>
#include <kvs/ExternalFaces>

// 節点数と要素数
const size_t nnodes = 7;
const size_t ncells = 5;

// 数値データのベクトル長
const size_t veclen = 1;

// 座標値配列の定義
kvs::Real32 CoordArray[ nnodes * 3 ] = {
    0.0,  7.0,  7.0,  // 点0の座標
    5.0, 14.0,  7.0,  // 点1の座標
    9.0,  7.0,  7.0,  // 点2の座標
    4.0,  9.0, 14.0,  // 点3の座標
    4.0,  9.0,  0.0,  // 点4の座標
    5.0,  4.0,  4.0,  // 点5の座標
    4.0,  0.0,  9.0   // 点6の座標
};

// 数値データ
kvs::Real32 ValueArray[ nnodes * veclen ] = {
    0.8, // 点0の数値データ
    0.3, // 点1の数値データ
    0.4, // 点2の数値データ
    0.4, // 点3の数値データ
    0.2, // 点4の数値データ
    0.5, // 点5の数値データ
    0.3  // 点6の数値データ
};

// 接続情報配列の定義
kvs::UInt32 ConnectionArray[ ncells * 4 ] = {
    0, 1, 2, 3, // 点0, 1, 2, 3を接続（四面体0）
    0, 1, 2, 4, // 点0, 1, 2, 4を接続（四面体1）
    0, 2, 4, 5, // 点0, 2, 4, 5を接続（四面体2）
    0, 2, 5, 6, // 点0, 2, 5, 6を接続（四面体3）
    0, 2, 3, 6  // 点0, 2, 3, 6を接続（四面体4）
};

// 非構造格子型ボリュームオブジェクト（四面体１次要素）を生成する関数
kvs::UnstructuredVolumeObject* CreateUnstructuredVolumeObject()
{
    // KVSの配列クラス（kvs::ValueArray）および動的型配列クラス（kvs::AnyValueArray）にセットする。
    kvs::ValueArray<kvs::Real32> coords( CoordArray, sizeof( CoordArray ) / sizeof( kvs::Real32)  );
    kvs::ValueArray<kvs::UInt32> connections( ConnectionArray, sizeof( ConnectionArray ) / sizeof( kvs::UInt32) );
    kvs::ValueArray<kvs::Real32> values( ValueArray, sizeof( ValueArray ) / sizeof( kvs::Real32) );

    // 非構造格子型ボリュームオブジェクトを生成する。
    kvs::UnstructuredVolumeObject* object = new kvs::UnstructuredVolumeObject();
    object->setCellType( kvs::UnstructuredVolumeObject::Tetrahedra );
    object->setVeclen( veclen );
    object->setNumberOfNodes( nnodes );
    object->setNumberOfCells( ncells );
    object->setCoords( coords );
    object->setConnections( connections );
    object->setValues( values );

    return object;
}

// メイン関数
int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    // 非構造格子型ボリュームオブジェクト（四面体１次要素）の生成
    kvs::UnstructuredVolumeObject* volume = CreateUnstructuredVolumeObject();

    // 境界面ポリゴンの抽出
    // ※ボリュームデータをいったんポリゴンデータに変換する。
    kvs::PolygonObject* object = new kvs::ExternalFaces( volume );

    // ボリュームデータの削除
    // ※ポリゴンデータに変換したため元データを削除する。
    delete volume;

    kvs::glut::Screen screen( &app );
    screen.setTitle( "Unstructured Volume Object" );
    screen.registerObject( object );
    screen.show();

    return app.run();
}
```