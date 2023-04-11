## 1.1 準備
KVSのコンパイルには、C++コンパイラが必要です。Windowsの場合は、Microsoft Visual C++を利用します。また、Linux/Mac OS Xの場合は、gcc (g++) およびmakeを利用します。その他にも、C++コンパイラはいくつか存在しますが、ここでは上記の２つのコンパイラの利用を想定して説明します。KVSは描画基盤ソフトウェアとしてOpenGLを利用しており、可視化アプリケーションを開発する場合、可視化結果をウィンドウに表示するためにGLUTが必要となります。また、KVSではOpenGLの拡張機能利用の環境依存性を減らすためにGLEWを利用しています。Windows環境でKVSを利用する場合には、GLEWをインストールする必要があります。Mac/Linux環境では、インストールの必要はありませんが、インストールした場合はGLEWの機能が有効になります。以下では、各環境向けにGLEWのインストール方法についても説明しています。特に制限などがなければGLEWもインストールしておいてください。

### 1.1.1 Windows環境

#### コンパイラのインストール
Windowsの場合は、Microsoft Visual Studioを利用します。無料版のVisual Studio Communityエディションを利用することが可能ですので、以下からインストーラをダウンロードし、実行してください。ワークロードで「C++によるデスクトップ開発」を選択してください。必要に応じてそのほかの機能もインストールしてください。

[Visual Studio Community](https://www.visualstudio.com/ja/downloads/?rr=https%3A%2F%2Fwww.microsoft.com%2Fja-jp%2Fdev%2Fproducts%2Fcommunity.aspx)

Visual Studio 2019の場合は、Visual Studio Installerの「個別コンポーネント」から以下のコンポーネントをインストールしておいてください。
* Windows 10 SDK
* MSVC v142 - VS2019 C++ x64/x86 ビルドツール
* C++コア機能

Visual Studio 2022の場合は、Visual Studio Installerの「C++によるデスクトップ開発」を選択し、インストールの詳細で以下のコンポーネントがチェックされていることを確認し（チェックされていなければチェックする）、それらをインストールしておいてください。
* Windows 11 SDK
* MSVC v143 - VS2022 C++ x64/x86 ビルドツール
* C++コアデスクトップ機能

#### GLUTのインストール
GLUTは以下のサイトからバイナリをダウンロードすることができます。

[Nate Robins - OpenGL - GLUT for Win32](http://www.xmission.com/~nate/glut.html)

「glut-3.7.6-bin.zip (117 KB) 」をクリックし、ZIPファイルをダウンロードしてください。ファイル解凍後、そこに含まれる以下のファイルを指定するフォルダにコピーしてください。

|ファイル名|コピー先|
|:--|:--|
|glut32.dll|<ul><li>**Windows 32bitの場合**<br>C:\Windows\System32</li><li>**Windows 64bit版の場合**<br>C:\Windows\SysWOW64</li></ul>|
|glut32.lib|<ul><li>**Visual Studio 2010 (Windows XP 32bit)の場合**<br>C:\Program Files\Microsoft SDKs\Windows\v7.0A\Lib</li><li>**Visual Studio 2010 (Windows 7 64bit)の場合**<br>C:\Program Files (x86)\Microsoft SDKs\Windows\v7.0A\Lib</li><li>**Visual Studio 2012 (Windows 7/8 64bit)の場合**<br>C:\Program Files (x86)\Windows Kits\8.0\Lib\win8\um\x86</li><li>**Visual Studio 2013 (Windows 7/8/8.1 64bit)の場合**<br>C:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x86</li><li>**Visual Studio 2015 (Windows 7/8/8.1 64bit)の場合**<br>C:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x86</li><li>**Visual Studio 2017/2019/2022 (Windows 10/11 64bit)の場合**<br>C:\Program Files (x86)\Windows Kits\10\Lib\10.x.xxxxx.x\um\x86</li></ul>|
|glut.h|<ul><li>**Visual Studio 2010 (Windows XP 32bit)の場合**<br>C:\Program Files\Microsoft SDKs\Windows\v7.0A\Include\gl</li><li>**Visual Studio 2010 (Windows 7 64bit)の場合**<br>C:\Program Files (x86)\Microsoft SDKs\Windows\v7.0A\Include\gl</li><li>**Visual Studio 2012 (Windows 7/8 64bit)の場合**<br>C:\Program Files (x86)\Windows Kits\8.0\Include\um\gl</li><li>**Visual Studio 2013 (Windows 7/8/8.1 64bitの場合)**<br>C:\Program Files (x86)\Windows Kits\8.1\Include\um\gl</li><li>**Visual Studio 2015 (Windows 7/8/8.1 64bit)の場合**<br>C:\Program Files (x86)\Windows Kits\8.1\Include\um\gl</li><li>**Visual Studio 2017/2019/2022 (Windows 10/11 64bit)の場合**<br>C:\Program Files (x86)\Windows Kits\10\Include\10.x.xxxxx.x\um\gl</li></ul>|

※ファイルのコピー先は、Visual Studioのバージョンによって異なります。上に記述のない環境については、過去のバージョンのコピー先から類推して適切なフォルダにファイルをコピーしてください。

#### GLEWのインストール

GLEWは以下のサイトからバイナリをダウンロードすることができます。

[GLEW: The OpenGL Extension Wrangler Library](http://glew.sourceforge.net/)

「Windows 32-bit and 64-bit」をクリックし、ZIPファイルをダウンロードしてください。Windows7を利用している場合でも、トラブルを避けるため、64bit版ではなく32bit版（x64フォルダではなくwin32フォルダに入っているファイル）をインストールしてください。ファイル解凍後、GLUTと同様に、そこに含まれる以下のファイルを指定するフォルダにコピーしてください。

|ファイル名|コピー先|
|:--|:--|
|glew32.dll|glut32.dllのコピー先と同じ|
|glew32.lib, glew32s.lib|glut32.libのコピー先と同じ|
|glew.h, wglew.h|glut.hのコピー先と同じ|

### 1.1.2 Linux環境

#### コンパイラのインストール
Linuxの場合は、各ディストリビューションに応じたパッケージ管理用GUIアプリケーション（たとえば、UbuntuではSynaptic）を利用してコンパイラ（g++とmake）をインストールすることができます。

ターミナルからインストールすることも可能です。Ubuntuでは、以下のようにして必要なパッケージ一式をインストールすることもできます。

```
> sudo apt-get install build-essential
```

#### GLUTのインストール
GLUTもコンパイラと同様にパッケージ管理用GUIアプリケーションから簡単にインストールできます。ただし、インストールの際は、devキーワードが付いた開発用パッケージをインストールしてください。また、GLUTはfreeglutという名前でパッケージ管理されていることが多いです。freeglutというパッケージがある場合はそちらをインストールしてください。

ターミナルからインストールする場合、たとえば、Ubuntuでは以下のようにしてインストールすることができます。以下では、バージョン3をインストールする例を示しています。

```
> sudo apt-get install freeglut3-dev libglut3-dev
```

#### GLEWのインストール
GLEWもGLUTと同様に開発用パッケージをインストールしてください。Ubuntuを利用している場合、ターミナルから以下のようにしてインストールすることができます。もちろん、Synapticなどを利用してインストールすることも可能です。以下では、バージョン1.5をインストールする例を示しています。

```
> sudo apt-get install libglew1.5-dev
```

### 1.1.3 Mac OS X環境

#### コンパイラのインストール
Mac OS Xの場合は、Xcodeをインストールするとgcc (g++) およびmakeコマンドがインストールされます。App StoreからXcodeをダウンロードしインストールしてください。

[App Store](https://apps.apple.com/jp/app/xcode/id497799835?ls=1&mt=12)

Xcodeのインストールが完了したら、ターミナル（「アプリケーション」→「ユーティリティ」→「ターミナル.app」）を開き、以下のようにして、Command Line Tootlsをインストールしてください。

```
> xcode-select --install
```

#### GLUTのインストール
Mac OS Xでは、GLUTは既にインストールされていますので、あらためてインストールする必要はありません。

#### GLEWのインストール
GLEWは、Homebrewというパッケージ管理ソフトウェアを利用して、インストールすることができます。先に示したGLEWのサイトからソースコードをダウンロードしコンパイルすることも可能ですが、ここではHomebrewを利用したインストール方法について説明します。

まず、ターミナルを開き、以下のようにしてHomebrewをインストールしてください。

```
> /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Homebrewの詳細については、以下のサイトを参考にしてください。

[Homebrew](https://brew.sh/index_ja.html)

Homebrewをインストール後、ターミナルから、以下のようにしてGLEWをインストールすることができます。

```
> brew install glew
```

追記：MacではGLEWのインストールは必須ではありません。インストールしても問題ないですが、GLEWなしでもKVSは動作します。Homebrewは、インストールしておいてください。