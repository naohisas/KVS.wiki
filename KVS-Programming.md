#2. KVSプログラミング

KVSの導入が完了すると、それを利用して可視化プログラムを作成することができます。ここでは、簡単なプログラムを作成しながら、KVSに実装されているクラスの利用方法、および、プログラムの実行方法などについて概要を説明します。KVSを使った可視化プログラムの構造の詳細は次章以降で説明します。

+ [プログラムの作成と実行](#21-プログラムの作成と実行)
+ [データの描画](#22-データの描画)
+ [OpenGLの利用](#23-openglの利用)

##2.1 プログラムの作成と実行

ここでは、現在利用しているKVSのバージョン番号を表示するプログラムの作成をとおして、プログラムの「作成→コンパイル→実行」といった一連の流れについて説明します。

###2.1.1 作成

最初に、作業用フォルダを作成します。「lesson1」という名前のフォルダを作成し、そのフォルダ内に「main.cpp」という名前のファイルを作成してください。このとき、ファイルの拡張子は、必ず「cpp」としてください。

KVSのバージョン番号は、メジャーバージョン、マイナーバージョン、パッチバージョンの3つの番号からなります。通常、「メジャーバージョン.マイナーバージョン.パッチバージョン」というようにそれぞれ「.」で区切って表しています。それぞれの番号は、以下の3つのメソッドを利用して取得することで利用可能となります。

```cpp
size_t major = kvs::Version::MajorNumber(); // メジャーバージョン番号の取得
size_t minor = kvs::Version::MinorNumber(); // マイナーバージョン番号の取得
size_t patch = kvs::Version::PatchNumber(); // パッチバージョン番号の取得
```

KVSに実装されているすべてのクラスおよびメソッドは、名前空間「kvs」内に定義されています。上記の例では、たとえば、「kvs::Version::MajorNumber()」は、「名前空間kvsに定義されているVersion::MajorNumberメソッド」を表しています。

これらのメソッドを利用するときには、適切にヘッダファイルをインクルードする必要があります。KVSでは、利用したいクラスに対して、「#include <kvs/クラス名>」または「#include <kvs/名前空間名>」という形式で記述します。

先の3つのメソッドに対しては、以下のようにしてヘッダファイルをインクルードします。

```cpp
#include <kvs/Version>
```

これらのメソッドを利用してKVSのバージョン番号を表示するプログラムを以下に示します。エディタでmain.cppを開き、以下を記述した後、保存してください。

```cpp
#include <kvs/Version>
#include <iostream>

int main()
{
    size_t major = kvs::Version::MajorNumber(); // メジャーバージョン番号の取得
    size_t minor = kvs::Version::MinorNumber(); // マイナーバージョン番号の取得
    size_t patch = kvs::Version::PatchNumber(); // パッチバージョン番号の取得

    // バージョン情報を表示する。
    std::cout << "KVS " << major << "." << minor << "." << patch << std::endl;

    return 0;
}
```

###2.1.2 コンパイル

作成したプログラムをコンパイルします。ターミナルを開き、プログラムを作成したlesson1フォルダに移動してください。

```
> cd lesson1
```

一般的に、作成したプログラムをコンパイルするときには、必要なライブラリのリンクやパスなどを適切に設定する必要があります。また、コンパイラによってその方法は異なります。KVSを利用して作成したプログラムをコンパイルするときにも、そのような設定が必要となりますが、KVSではkvsmakeコマンドを利用してコンパイルすることで、それらの手間を軽減しています。

まず、kvsmakeコマンドを利用してMakefileを作成します。kvsmakeコマンドに「-G」オプションを付けて実行します。「-G」オプションを付けることで、コンパイル後にカレントフォルダと同名の実行ファイルが生成されます。ここでは、lesson1という名前の実行ファイルが生成されます。

```
> kvsmake -G
```

上記コマンドを実行すると、Windows環境では「Makefile.vc.kvs」が、Linux / Mac環境では「Makefile.kvs」が生成されます。以下のように、kvsmakeコマンドを引数なしで実行することで、Makefile内に記述された情報をもとにコンパイルすることができます。

```
> kvsmake
```

実行ファイル名を独自に指定する場合は、「-G」オプションではなく「-g」オプションを利用します。以下の例では、「sample」という実行ファイル名を指定し、コンパイルしています。

```
> kvsmake -g sample
> kvsmake
```

###2.1.3 実行

コンパイルが正常に終了すると、カレントフォルダに「lesson1」という実行ファイルが生成されます。Windows環境では、「lesson1.exe」という実行ファイル名となります。

Windows環境の場合、以下のようにして実行します。

```
> lesson1.exe
```

Linux/Mac環境の場合、以下のようにして実行します。

```
> ./lesson1
```

実行結果は、たとえば、利用しているKVSのバージョンが1.0.0の場合、以下のようになります。

```
KVS 1.0.0
```

##2.2 データの描画

KVSを使ってポリゴンデータを表示するプログラムを作成し、可視化プログラムの基本構造を説明します。

###2.2.1 スクリーンの作成

前説と同様に、作業フォルダを作成します。「lesson2」という名前のフォルダを作成し、そのフォルダ内に「main.cpp」という名前のファイルを作成してください。

KVSを使った可視化プログラムでは、データを表示するために、以下の2つのクラスを利用します。この2つのクラスは、SupportGLUTに含まれるクラスです。KVSでは、デスクトップ上にウィンドウを表示したり、マウスやキーボードを利用して操作するためにGLUTライブラリを利用しています。

```cpp
kvs::glut::Application
kvs::glut::Screen
```

+ kvs::glut::Applicationクラスは、GLUTを使ったアプリケーションを統括するクラスです。１つのアプリーションに１つだけ定義します。
+ kvs::glut::Screenクラスは、表示されるウィンドウ上に実際にデータを描画するための基盤となるクラスです。複数定義した場合、複数のウィンドウが表示されます。

これらのクラスを利用するために、以下のようにヘッダファイルをインクルードします。

```cpp
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
```

エディタで「main.cpp」を開き、以下のように、可視化プログラムの骨格を記述します。

```cpp
#include <kvs/glut/Application>
#include <kvs/glut/Screen>

int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    kvs::glut::Screen screen( &app );
    screen.show();

    return app.run();
}
```

+ 6行目：アプリケーション変数（app）を定義します。引数に、コマンドライン引数の数（argc）と値（argv）を指定します。
+ 8行目：スクリーン変数（screen）を定義します。引数に、アプリケーション変数へのポインタを指定します。
+ 9行目：スクリーン変数のshowメソッドをコールしてスクリーンを表示します。
+ 11行目：アプリケーション変数のrunメソッドをコールしてプログラムを実行します。

###2.2.2 ポリゴンデータの読み込み

次に、ポリゴンデータを読み込む処理を記述します。ポリゴンデータを読み込むために、以下の2つのクラスを利用します。

```cpp
kvs::PolygonObject
kvs::PolygonImporter
```

+ kvs::PolygonObjectクラスは、ポリゴンデータを構成するデータを格納しておくためのクラスです。
+ kvs::PolygonImporterクラスは、ポリゴンデータファイルを読み込み、kvs::PolygonObjectクラスへデータを格納するためのクラスです。

必要なヘッダファイルは、以下のようにしてインクルードすることができます。

```cpp
#include <kvs/PolygonObject>
#include <kvs/PolygonImporter>
```

これらのクラスを使って、以下にようにしてポリゴンデータを読み込み、kvs::PolygonObjectクラスとして定義されるオブジェクト変数（object）に格納することができます。データは、コマンドラインの第一引数でそのファイル名が指定されるとします。

```cpp
kvs::PolygonObject* object = new kvs::PolygonImporter( argv[1] );
```

###2.2.3 スクリーンへの登録

KVSでは、読み込んだポリゴンデータをスクリーンに登録することによって、ウィンドウ内に表示します。具体的には、以下のようにスクリーン変数（screen）のregisterObjectメソッドを利用して登録することができます。

```cpp
screen.registerObject( object );
```

スクリーンに登録されたデータは、KVS内部でメモリ管理されるため、データ読み込み時に確保したメモリを明示的に解放する必要はありません。つまり、メモリ確保されたobjectをdeleteする必要はありません。

###2.2.4 コンパイルと実行

完成したプログラムは、以下のようになります。

```cpp
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/PolygonObject>
#include <kvs/PolygonImporter>

int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    kvs::PolygonObject* object = new kvs::PolygonImporter( argv[1] );

    kvs::glut::Screen screen( &app );
    screen.registerObject( object );
    screen.show();

    return app.run();
}
```

ターミナルを開き、プログラムをコンパイルします。「lesson2」フォルダに移動し、以下のようにしてコンパイルしてください。

```
> cd lesson2
> kvsmake -G
> kvsmake
```

正常にコンパイルができたら、プログラムを実行します。表示するポリゴンデータは、KVSのテストデータを利用します。ここから、テストデータをダウンロードしてください。展開したフォルダ内にあるポリゴンデータpolygon.kvsmlをlesson2フォルダにコピーしてください。

+ Windows環境の場合

```
> lesson2.exe polygon.kvsml
```

+ Linux/Mac環境の場合

```
> ./lesson2 polygon.kvsml
```

##2.3 OpenGLの利用

KVSでは、データを描画するためにOpenGLを利用しています。前節で説明したポリゴンデータを描画するkvs::PolygonRendererも内部でOpenGL関数を利用して実装しています。ここでは、利用者が独自にOpenGL関数を利用して三角形を描画する方法について説明します。

###2.3.1 スクリーンの作成

最初に、作業用フォルダを作成します。「lesson3」という名前のフォルダを作成し、そのフォルダ内に「main.cpp」という名前のファイルを作成してください。そして、前節と同じように、main.cppに以下のように可視化プログラムの骨格を記述してください。

```cpp
#include <kvs/glut/Application>
#include <kvs/glut/Screen>

int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    kvs::glut::Screen screen( &app );
    screen.show();

    return app.run();
}
```

###2.3.2 描画イベントの作成

三角形を描画するために、描画イベントを作成します。まず、OpenGL関数を利用するために必要なヘッダファイルをインクルードします。KVSでは、利用しているOSへの依存をなくすため、以下のようにしてヘッダファイルをインクルードします。

```cpp
#include <kvs/OpenGL>
```

次に、描画イベントを作成します。KVSでは、描画イベントを作成するために、kvs::PaintEventListenerクラスを利用します。以下のようにヘッダファールをインクルードしてください。

```cpp
#include <kvs/PaintEventListener>
```

描画イベントを定義するためには、kvs::PaintEventListenerクラスを継承した独自クラスを作成します。そして、そのクラス内部で、updateメソッドを実装します。このメソッドは、kvs::PaintEventListenerクラス内で仮想関数として定義されています。ここでは、以下のように、三角形を描画するための独自クラスPaintEventを定義します。

```cpp
class PaintEvent : public kvs::PaintEventListener
{
public:

    void update();
};
```

描画する三角形を定義します。KVSの初期設定では、カメラ（視点）は基準空間座標系（世界座標系）上の(0,0,12)に設定されており、その座標系の原点を見ています。可視化プログラム起動時には、ウィンドウのサイズは512x512と設定されており、その中央が世界座標系原点と一致します。そして、カメラの画角の初期値は、45度に設定されているため、ウィンドウ内に描画される空間の領域は、世界座標系のX軸方向に-5〜5、Y軸方向に-5〜5となります。

上記のように設定される空間に対して、ウィンドウの中央に三角形を描画するために、以下のように、頂点座標値v0,v1,v2とそれに対応する色c0,c1,c2を設定します。

+ 座標値：v0 = (0, 3, 0), v1 = (3, -3, 0), v2 = (-3, -3, 0)
+ 色： c0 = (255, 0, 0), c1 = (0, 255, 0), c2 = (0, 0, 255)

このように定義される三角形を、OpenGL関数を使ってupdateメソッド内に記述します。

```cpp
void PaintEvent::update()
{
    glBegin( GL_TRIANGLES );
    glColor3ub( 255,   0,   0 ); glVertex3d(  0.0,  3.0, 0.0 ); // c0, v0
    glColor3ub(   0, 255,   0 ); glVertex3d(  3.0, -3.0, 0.0 ); // c1, v1
    glColor3ub(   0,   0, 255 ); glVertex3d( -3.0, -3.0, 0.0 ); // c2, v2
    glEnd();
}
```

###2.3.3 スクリーンへの登録

作成した描画イベントをインスタンスし、スクリーンへ登録します。

```cpp
PaintEvent paint_event;
screen.addEvent( &paint_event );
```

###2.3.4 コンパイルと実行

完成したプログラムは以下のようになります。

```cpp
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/OpenGL>
#include <kvs/PaintEventListener>

class PaintEvent : public kvs::PaintEventListener
{
public:

    void update();
};

void PaintEvent::update()
{
    glBegin( GL_TRIANGLES );
    glColor3ub( 255,   0,   0 ); glVertex3d(  0.0,  3.0, 0.0 ); // c0, v0
    glColor3ub(   0, 255,   0 ); glVertex3d(  3.0, -3.0, 0.0 ); // c1, v1
    glColor3ub(   0,   0, 255 ); glVertex3d( -3.0, -3.0, 0.0 ); // c2, v2
    glEnd();
}

int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    PaintEvent paint_event;

    kvs::glut::Screen screen( &app );
    screen.addPaintEvent( &paint_event );
    screen.show();

    return app.run();
}
```

前節と同様に、ターミナルを開き、プログラムをコンパイルします。「lesson3」フォルダに移動し、以下のようにしてコンパイルしてください。

```
> cd lesson3
> kvsmake -G
> kvsmake
```

コンパイルが終了したら、プログラムを実行します。

+ Windows環境

```
> lesson3.exe
```

+ Linux/Mac環境

```
> ./lesson3
```