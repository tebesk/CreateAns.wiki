1.　もとのファイルを半分にし、Denoise&Threshをかける。（CreateTestData.py）

2.　回答ラインを抽出し、半分の画像になるようにする。（HalfAnsMaker.py）

3.　1に対して、2で作ったデータを貼り付ける。（Ans_Checker.py）

4.　3を用いて、ラインより右側の組織領域を抽出する。(AreaFinder.py)

## 2016.10.11
以上をすべてこなすものをCreateTestDataに追加

+ 同時に新たにファンクションファイルを作成
* FindRed.py：　回答ラインを探す。
* OrgorNot.py　組織か組織領域でないかを判断

## 2016.10.14
* getCatheterArea.py 安藤くんが引いた回答データのカテーテル部分（R0,B255,G0）を抽出する。 
* BleRedAnsMake.py　 カテーテル領域を保存した画像と組織領域を抽出した画像を統合させて、回答データを作成する。
　　　　　　　　　　　 カテーテル領域は青、組織領域は赤で示される。