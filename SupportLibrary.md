## 1.3 サポートライブラリ

KVSではいくつかの外部ライブラリをサポートしています。設定ファイル（kvs.conf）の対応するフラグを有効化し（0を1にする）コンパイルすることで、プログラム開発においてその機能を利用することができます。

### 1.3.1 ライブラリ

現在、KVSがサポートする外部ライブラリは以下のとおりです。ただし、利用するライブラリはあらかじめインストールしておく必要があります。

|ライブラリ名|フラグ名|説明|
|:--|:--|:--|
|OpenGL|KVS_ENABLE_OPENGL|OpenGLを有効化するフラグ|
|OSMesa|KVS_ENABLE_OSMESA|OSMesa（OpenGLのソフトウェア実装）を有効化するフラグ|
|GLU|KVS_ENABLE_GLU|GLU（OpenGL Utility Library）を有効化するフラグ|
|GLEW|KVS_ENABLE_GLEW|GLEW（OpenGL Extension Wrangler Library）を有効化するフラグ|
|CUDA|KVS_SUPPORT_CUDA|CUDAサポートクラスを追加するフラグ|
|GLUT|KVS_SUPPORT_GLUT|GLUTサポートクラスを追加するフラグ|
|OpenCV|KVS_SUPPORT_OPENCV|OpenCVサポートクラスを追加するフラグ|
|Qt|KVS_SUPPORT_QT|Qtサポートクラスを追加するフラグ|

### 1.3.2 設定例

GLUTおよびGLEWを事前にインストールしている場合のkvs.confの設定例を以下に示します。KVS_SUPPORT_GLUTおよびKVS_ENABLE_GLEWが1となっていることを確認してください。また、これらの他にOpenGLを利用するので、KVS_ENABLE_OPENGLおよびKVS_ENABLE_GLUも1となっていることを確認してください。KVS_ENABLE_GLUについては0（無効）になっていてもKVSをコンパイルすることは可能ですが、ユーザプログラム内でGLU関数を使っている場合は、1（有効）にしてください。KVS_ENABLE_OPENGLを0（無効）にした場合は、KVS_ENABLE_GLU, KVS_ENABLE_GLEW, KVS_SUPPORT_GLUTは、内部で自動的に無効化されます。

```
KVS_ENABLE_OPENGL     = 1 ※1になっていることを確認
KVS_ENABLE_OSMESA     = 0
KVS_ENABLE_GLU        = 1 ※1になっていることを確認
KVS_ENABLE_GLEW       = 1 ※1になっていることを確認
KVS_ENABLE_OPENMP     = 0
KVS_ENABLE_DEPRECATED = 0

KVS_SUPPORT_CUDA      = 0
KVS_SUPPORT_GLUT      = 1 ※1になっていることを確認
KVS_SUPPORT_OPENCV    = 0
KVS_SUPPORT_QT        = 0
```