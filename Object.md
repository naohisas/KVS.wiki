#3. オブジェクト

KVSでは、描画の対象となるデータはオブジェクト（object）と呼ばれ、幾何オブジェクト（geometric object）と３次元空間中に分布する数値データを表すボリュームオブジェクト（volumetric object）に大別されます。

幾何オブジェクトは、点・線分・面（ポリゴン）からなるデータであり、OpenGLやDirect Xといった一般的なグラフィックスライブラリで、基本的な描画要素として標準的にサポートされています。KVSでは、点オブジェクト（point object）、線分オブジェクト（line object）、ポリゴンオブジェクト（polygon object）をつかってそれらのデータ構造を表現することが可能です。

ボリュームオブジェクトは、３次元空間中に離散的に分布する数値データとして表現されます。そして、３次元空間は、多くの場合、格子（要素）と呼ばれる小立体に分割され、数値データは格子の頂点（節点）で定義されています。KVSでは、表現することのできる３次元空間の複雑度に応じて、格子を構造格子と非構造格子に分類し、それぞれ構造格子型ボリュームオブジェクト（structured volume object）と非構造格子型ボリュームオブジェクト（unstructured volume object）として表現しています。

![KVS Object](https://lh3.googleusercontent.com/_X4cB5gzzR7o/TdKMhGy0fuI/AAAAAAAAAC0/wTL77ongyZI/s800/KVSObjects.png)

ここでは、KVSで実装されている各オブジェクトのデータ構造とその取り扱い方について説明します。

+ [点オブジェクト](Point Object)
+ [線分オブジェクト](Line Object)
+ [ポリゴンオブジェクト](Polygon Object)
+ [構造格子型ボリュームオブジェクト](#34-構造格子型ボリュームオブジェクト)
+ [非構造格子型ボリュームオブジェクト](#35-非構造格子型ボリュームオブジェクト)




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