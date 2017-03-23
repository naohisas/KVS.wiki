# 7. ファイルフォーマット

KVSでは、可視化の対象となるデータをハードディスク上に保存、または、ハードディスクから読み込むために、XML形式で記述された独自のファイルフォーマット（KVSML）を定義しています。

ここでは、KVSが標準的に扱うオブジェクトデータ形式（XML形式）について説明します。KVSで扱うオブジェクトデータは、幾何形状データ（Geometry object data）とボリューム形状データ（Volume object data）に分類され、以下の５種類のデータを処理の対象としています。

+ 幾何形状データ
    + 点データ（Point Object）
    + 線分データ（Line Object）
    + ポリゴンデータ（Polygon Object）
+ ボリューム形状データ
    + 構造格子型データ（Structured Volume Object）
    + 非構造格子型データ（Unstructured Volume Object）

それぞれのデータ形式について説明します。
