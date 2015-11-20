#1. 導入
KVSは、Windows、Linux、Mac OS X上で動作する可視化ライブラリで、C++で実装されたクラスライブラリとして実装されているので、プログラミングを始める前に、開発環境を準備する必要があります。ここでは、対応しているOSごとに開発環境の準備方法と、KVSの導入方法、動作確認方法について説明します。

+ [準備](#11-準備)
+ [設定](#12-設定)
+ [ライブラリサポート](#13-ライブラリサポート)
+ [インストール](#14-インストール)
+ [動作確認](#15-動作確認)

##1.1 準備
KVSのコンパイルには、C++コンパイラが必要です。Windowsの場合は、Microsoft Visual C++を利用します。また、Linux/Mac OS Xの場合は、gcc (g++) およびmakeを利用します。その他にも、C++コンパイラはいくつか存在しますが、ここでは上記の２つのコンパイラの利用を想定して説明します。また、KVSを利用して可視化アプリケーションを開発する場合、可視化結果をウィンドウに表示するためにGLUTが必要となります。また、KVSではGPUの高速化機能を利用するためにGLEWを利用しています。特に、制限などがない場合、この２つのライブラリを事前にインストールしておいてください。

 - KVS2.0からGLEWは必須となりました。

###1.1.1 Windows環境

* **コンパイラのインストール**

Windowsの場合は、Microsoft Visual C++を利用します。無料版のMicrosoft Visual C++ Express (Visual Studio Express for Desktop)を利用することが可能ですので、以下からインストーラをダウンロードし、指示に従いインストールしてください。

[Visual Studio Express](https://www.visualstudio.com/ja-jp/products/visual-studio-express-vs.aspx)

* **GLUTのインストール**

GLUTは以下のサイトからバイナリをダウンロードすることができます。

[Nate Robins - OpenGL - GLUT for Win32](http://www.xmission.com/~nate/glut.html)

「glut-3.7.6-bin.zip (117 KB) 」をクリックし、ZIPファイルをダウンロードしてください。ファイル解凍後、そこに含まれる以下のファイルを指定するフォルダにコピーしてください。

|ファイル名|コピー先|
|:--|:--|
|glut32.dll|C:\Windows\System32<br>C:\Windows\SysWOW64 (Windows 7/8/8.1 64bit版の場合)|
|glut32.lib|C:\Program Files\Microsoft SDKs\Windows\v7.0A\Lib|
|glut.h|C:\Program Files\Microsoft SDKs\Windows\v7.0A\Include\gl|

※コピー先のパス内の「v7.0A」はインストールするコンパイラのバージョンによって数字が異なるかもしれません。上記は、Microsoft Visual C++ 2010 Expressをインストールした場合の例を示しています。

* **GLEWのインストール**

GLEWは以下のサイトからバイナリをダウンロードすることができます。KVS2.0からGLEWが必須となりましたので事前にインストールしておいてください。

[GLEW: The OpenGL Extension Wrangler Library](http://glew.sourceforge.net/)

「Windows 32-bit」をクリックし、ZIPファイルをダウンロードしてください。Windows7を利用している場合でも、トラブルを避けるため、64bit版ではなく32bit版をインストールしてください。ファイル解凍後、GLUTと同様に、そこに含まれる以下のファイルを指定するフォルダにコピーしてください。

|ファイル名|コピー先|
|:--|:--|
|glew32.dll|C:\Windows\System32<br>C:\Windows\SysWOW64 (Windows 7/8/8.1 64bit版の場合)|
|glew32.lib, glew32s.lib|C:\Program Files\Microsoft SDKs\Windows\v7.0A\Lib|
|glew.h, wglew.h|C:\Program Files\Microsoft SDKs\Windows\v7.0A\Include\gl|

###1.1.2 Linux環境

* **コンパイラのインストール**

Linuxの場合は、各ディストリビューションに応じたパッケージ管理用GUIアプリケーション（たとえば、UbuntuではSynaptic）を利用してコンパイラ（g++とmake）をインストールすることができます。

ターミナルからインストールすることも可能です。Ubuntuでは、以下のようにして必要なパッケージ一式をインストールすることもできます。

```
> sudo apt-get install build-essential
```

* **GLUTのインストール**

GLUTもコンパイラと同様にパッケージ管理用GUIアプリケーションから簡単にインストールできます。ただし、インストールの際は、devキーワードが付いた開発用パッケージをインストールしてください。また、GLUTはfreeglutという名前でパッケージ管理されていることが多いです。freeglutというパッケージがある場合はそちらをインストールしてください。

ターミナルからインストールする場合、たとえば、Ubuntuでは以下のようにしてインストールすることができます。以下では、バージョン3をインストールする例を示しています。

```
> sudo apt-get install freeglut3-dev libglut3-dev
```

* **GLEWのインストール**

GLEWもGLUTと同様に開発用パッケージをインストールしてください。Ubuntuを利用している場合、ターミナルから以下のようにしてインストールすることができます。もちろん、Synapticなどを利用してインストールすることも可能です。以下では、バージョン1.5をインストールする例を示しています。

```
> sudo apt-get install libglew1.5-dev
```

###1.1.3 Mac OS X環境

* **コンパイラのインストール**

Mac OS Xの場合は、Xcodeをインストールするとgcc (g++) およびmakeコマンドがインストールされます。付属DVDもしくはMac Dev CenterからXcodeをダウンロードしインストールしてください。Mac OS X 10.7 Lion を利用している人は、App Storeからダウンロードおよびインストールができます。

[Mac Dev Center](http://developer.apple.com/devcenter/mac/index.action)<br>
[App Store](http://click.linksynergy.com/fs-bin/click?id=i21s0ZPB3B8&subid=&offerid=94348.1&type=10&tmpid=3910&RD_PARM1=http%3A%2F%2Fitunes.apple.com%2Fjp%2Fapp%2Fxcode%2Fid448457090%3Fmt%3D12)

* **GLUTのインストール**

Mac OS Xでは、GLUTは既にインストールされていますので、あらためてインストールする必要はありません。

* **GLEWのインストール**

GLEWは、MacPortsというパッケージ管理ソフトウェアを利用して、インストールすることができます。先に示したGLEWのサイトからソースコードをダウンロードしコンパイルすることも可能ですが、ここではMacPortsを利用したインストール方法について説明します。

まず、以下からOSのバージョンにあったMacPortsのパッケージ（pkgファイル）をダウンロードし、インストールしてください。

[The MacPorts Project](http://www.macports.org/)

MacPortsをインストール後、ターミナル（「アプリケーション」→「ユーティリティ」→「ターミナル.app」）を開き、以下のようにしてGLEWをインストールすることができます。

```
> sudo port install glew
```

##1.2 設定

KVSのコンパイルおよびインストールを行う前に各OSに応じて環境変数「KVS_DIR」を設定しておく必要があります。コンパイルされたライブラリファイルおよびヘッダファイルはKVS_DIRで指定されるディレクトリにインストール（コピー）されます。また、いくつかのKVSコマンドラインアプリケーションがKVS_DIRで指定されるディレクトリ下のbinにインストールされるため、そのディレクトリを環境変数「PATH」に追加しておく必要があります。さらに、KVSのコンパイルには、GLUTとGLEWのインストールが必要ですが、それらのライブラリを独自にインストールした場合やパスが設定されていないディレクトリにインストールした場合には、環境変数「KVS_GLUT_DIR」および「KVS_GLEW_DIR」を使ってそのパスを指定することができます。以下に、簡単な設定例を示します。

###1.2.1 Windows環境

Windowsの場合は、システムのプロパティから設定することができます。ここでは、「C:\kvs」にインストールすることを想定しています。環境変数に以下の変数と値を追加してください。混乱をさけるため、KVS_DIRで指定するフォルダは、KVSのソースコードを展開したフォルダとは別のフォルダを指定してください。

|変数|値|
|:--|:--|
|KVS_DIR|C:\kvs|
|PATH|%PATH%;%KVS_DIR%\bin|

GLUTおよびGLEWが、それぞれ、「C:\glut」および「C:\glew」にインストールされていることを想定して、以下のようにして環境変数KVS_GLUT_DIRとKVS_GLEW_DIRを指定することができます。ただし、それぞれのフォルダの直下には、include/GLおよびlibという名前のフォルダが存在し、それぞれフォルダにインクルードファイルとライブラリファイルが置かれていることを前提とします。パスがあらかじめ設定されているフォルダにインストールされている場合は、これらの環境変数を設定する必要はありません。

|変数|値|
|:--|:--|
|KVS_GLUT_DIR|C:\glut|
|KVS_GLEW_DIR|C:\glew|

* **Windows XPの場合**

「コントロールパネル」から「システム」を選択し、表示される「システムのプロパティ」ウィンドウ内の「詳細設定」タブにある「環境変数」ボタンをクリックして追加します。

* **Windows 7の場合**

「コントロールパネル」から「システム」を選択し、表示されるウィンドウの「システムの詳細設定」をクリックすると「システムのプロパティ」ウィンドウが表示されます。後は、Windows XPの場合と同様に環境変数を追加することができます。

###1.2.2 Linux/Mac OS X環境

Linux/Mac OS Xの場合は、以下のように環境変数を設定することができます。ここでは、「/usr/local/kvs」にインストールすることを想定しています。bashを利用している場合は、以下を「~/.bashrc」に記述します。その他のシェルについては、その規則に従い適切に設定してください。混乱をさけるため、KVS_DIRで指定するディレクトリは、KVSのソースコードを展開したディレクトリとは別のディレクトリを指定してください。

```
export KVS_DIR=/usr/local/kvs
export PATH=$KVS_DIR/bin:$PATH
```

GLUTおよびGLEWが、それぞれ、「/usr/local/glut」および「/usr/local/glew」にインストールされていることを想定して、以下のようにして環境変数KVS_GLUT_DIRとKVS_GLEW_DIRを指定することができます。ただし、それぞれのフォルダの直下には、include/GLおよびlibという名前のフォルダが存在し、それぞれフォルダにインクルードファイルとライブラリファイルが置かれていることを前提とします。パスがあらかじめ設定されているフォルダにインストールされている場合は、これらの環境変数を設定する必要はありません。

```
export KVS_GLUT_DIR=/usr/local/glut
export KVS_GLEW_DIR=/usr/local/glew
```

設定した環境変数を有効にしたい場合は、ターミナルを新たに開いて以後の処理を進めてください。すでにターミナルを開いている場合は、以下ようにしてsourceコマンドを実行することで、設定した環境変数をすぐに有効にすることができます。

```
> source ~/.bashrc
```

現在開いているターミナルに対して、一時的にパスを設定したい場合やパスを変更したい場合には、そのターミナル上で以下のコマンドを実行してください。

```
> export KVS_DIR=/usr/local/kvs
> export PATH=$KVS_DIR/bin:$PATH
```

KVS_GLUT_DIRおよびKVS_GLEW_DIRについても同様に設定するこができます。

```
> export KVS_GLUT_DIR=/usr/local/glut
> export KVS_GLEW_DIR=/usr/local/glew
```

##1.3 ライブラリサポート

KVSではいくつかの外部ライブラリをサポートしています。設定ファイル（kvs.conf）の対応するフラグを有効化し（0を1にする）コンパイルすることで、プログラム開発においてその機能を利用することができます。

###1.3.1 ライブラリ

現在、KVSがサポートする外部ライブラリは以下のとおりです。ただし、利用するライブラリはあらかじめインストールしておく必要があります。

|ライブラリ名|フラグ名|説明|
|:--|:--|:--|
|CUDA|KVS_SUPPORT_CUDA|NVIDIA社が提供するGPU向け開発環境|
|GLEW|KVS_SUPPORT_GLEW|OpenGLの拡張機能を容易に利用するためのライブラリ※KVS2.0から必須となりました|
|GLUT|KVS_SUPPORT_GLUT|ウィンドウの制御などをOSに依存せず行うためのOpenGL準拠のライブラリ|
|OpenCV|KVS_SUPPORT_OPENCV|インテル社が開発したコンピュータビジョン向けライブラリ※KVS2.0から非対応となりました|
|Qt|KVS_SUPPORT_QT|ノキア社が開発するOSに依存しないUI開発ライブラリ|
|SAGE|KVS_SUPPORT_SAGE|イリノイ大学（EVL）が開発するタイルドディスプレイ向けライブラリ※KVS2.0から非対応となりました|
|OpenCABIN|KVS_SUPPORT_OPENCABIN|東京大学が開発した没入型表示装置およびタイルドディスプレイ向けライブラリ※KVS2.0から非対応となりました|

###1.3.2 設定例

GLUTおよびGLEWを事前にインストールしている場合のkvs.confの設定例を以下に示します。KVS_SUPPORT_GLUTは初期状態で1となっていますので、KVS_SUPPORT_GLEWを1にしてください。GPUが搭載されていない環境やOpenGL拡張機能を利用しない場合などはKVS_SUPPORT_GLEWは0にしてください。

```
KVS_SUPPORT_CAVE      = 0    ※廃止
KVS_SUPPORT_CUDA      = 0
KVS_SUPPORT_GLEW      = 1    ※KVS2.0から必須となったため廃止
KVS_SUPPORT_GLUT      = 1
KVS_SUPPORT_OPENCV    = 0
KVS_SUPPORT_QT        = 0
KVS_SUPPORT_SAGE      = 0    ※KVS2.0から非対応となったため廃止
KVS_SUPPORT_OPENCABIN = 0    ※KVS2.0から非対応となったため廃止
```

##1.4 インストール

適当な場所にソースコードをダウンロードまたはgitを利用してチェックアウトしてください。混乱を避けるために、ダウンロードしたソースコードを解凍するディレクトリと環境変数KVS_DIRで指定するディレクトリは別ディレクトリとしてください。

###1.4.1 Windows環境

* **コンパイル**

KVSのコンパイルおよびインストールは、コマンドプロンプト上で行います。「スタート」から「すべてのプログラム」を選択し、「Microsoft Visual Studio 2010 Express」から「Visual Studio コマンドプロンプト」をクリック、コマンドプロンプトを起動してください。

Windows環境（Microsoft Visual C++）では、nmakeコマンドを利用してKVSをコンパイルします。以下に実行例を示します。KVSのソースコードは「C:\tmp」下にkvsという名前で展開されているとします。

```
 > cd C:\tmp\kvs      ※ C:\tmp\kvs に移動
 > nmake              ※ コンパイル
```

※コンパイル時間は、実行環境の性能に依存しますが、約2〜3分程度かかります。

デバッグモードでコンパイルを行うときは、以下のようにnmake時にオプション`DEBUG=1`をつけてコンパイルしてください。

```
> nmake DEBUG=1
```

また、オプション`rebuild`をつけると再コンパイル、オプション`clean`をつけるとコンパイル済みファイルの実行が可能です。

```
> nmake rebuild    ※ 再コンパイル
> nmake clean      ※ コンパイル済みファイル削除
```

* **インストール**

コンパイルが正常に終了した後、オプション`install`をつけてnmakeコマンドを実行します。インストールが実行されると、必要なライブラリファイルおよびヘッダファイルが、環境変数KVS_DIRで指定されたフォルダ下にコピーされます。

```
> nmake install    ※ インストール
```

* **アンインストール**

KVSのアンインストールは、オプション`uninstall`をつけてnmakeコマンドを実行することで実施されます。また、インストールしたディレクトリ（環境変数KVS_DIRで指定しているディレクトリ）を直接削除することでもアンインストールすることができます。

```
> nmake uninstall  ※ アンインストール
```

###1.4.2 Linux/Mac OS X環境

* **コンパイル**

LinuxおよびMac OS Xの場合は、nmakeではなくmakeコマンドを使ってKVSをコンパイルおよびインストールします。ホームディレクトリ直下のtmpディレクトリにkvsという名前でソースコードが展開されているとします。以下に実行例を示します。

```
> cd ~/tmp/kvs      ※ ~/tmp/kvs に移動
> make              ※ コンパイル
```

※コンパイル時間は、実行環境の性能に依存しますが、約2〜3分程度かかります。ccacheコマンドを事前にインストールしている場合は、２回目以降のコンパイル時間が短縮されます。

デバッグモードでコンパイルを行うときは、以下のようにmake時にオプション`DEBUG=1`をつけてコンパイルしてください。

```
> make DEBUG=1
```

また、オプション`rebuild`をつけると再コンパイル、オプション`clean`をつけるとコンパイル済みファイルの実行が可能です。

```
> make rebuild    ※ 再コンパイル
> make clean      ※ コンパイル済みファイル削除
```

* **インストール**

コンパイルが正常に終了した後、オプション`install`をつけてnmakeコマンドを実行します。インストールが実行されると、必要なライブラリファイルおよびヘッダファイルが、環境変数KVS_DIRで指定されたフォルダ下にコピーされます。

```
> make install    ※ インストール
```

ただし、環境変数KVS_DIRを、たとえば「/usr/local/kvs」と設定した場合、インストールの際にルート権限が必要となります。そのため、「make install」を実行する際は、管理者権限のあるユーザで実行してください。UbuntuやMac OS Xなどでは、sudoコマンドを利用して、以下のようにインストールすることが可能です。

```
> sudo make install
```

* **アンインストール**

KVSのアンインストールは、オプション`uninstall`をつけてnmakeコマンドを実行することで実施されます。また、インストールしたディレクトリ（環境変数KVS_DIRで指定しているディレクトリ）を直接削除することでもアンインストールすることができます。

```
> make uninstall  ※ アンインストール
```

ただし、管理者権限が必要となる場合には、インストール時と同様に、たとえばsudoコマンドを利用して、管理者権限のあるユーザでアンインストール処理を実行してください。

```
> sudo make uninstall  ※ アンインストール
```

##1.5 動作確認

正常にKVSがインストールされたかどうか確認します。ここでは、KVSのインストール後に利用可能になるコマンドを利用し、KVSが利用可能な状態であるか確認します。

###1.5.1 バージョンの確認

kvscheckコマンドを利用してインストールされたKVSのバージョンを確認します。ターミナル上で、以下のように入力し、表示されるバージョンを確認してください。

```
> kvscheck -version      ※ "kvscheck -version"と入力しエンターキーを押す。
KVS version: 1.0.0       ※ バージョン名が表示される。この例では、バージョン1.0.0である。
```

kvscheckのその他の用法については、こちらのページを参考にしてください。

###1.5.2 テストデータの表示

kvsviewコマンドを利用してテストデータを表示します。テストデータはここからダウンロードしてください。たとえば、ターミナル上で、以下のように入力すると、ロブスターデータの等値面表示ができます。

```
> cd KVSData
> kvsview -Isosurface lobster.ld
```

kvsviewのその他の用法については、こちらのページを参考にしてください。

###1.5.3 サンプルプログラムのコンパイル

kvsmakeコマンドを利用してサンプルプログラムをコンパイルし実行します。

* **Windowsの場合**

```
> cd Example\SupportGLUT\SimpleTriangle
> kvsmake -G
> kvsmake
> SimpleTriangle.exe
```

* **Linux/Macの場合**

```
> cd Example/SupportGLUT/SimpleTriangle
> kvsmake -G
> kvsmake
> ./SimpleTriangle
```

kvsmakeのその他の用法については、こちらのページを参考にしてください。