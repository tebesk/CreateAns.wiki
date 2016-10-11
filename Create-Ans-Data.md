1.　もとのファイルを半分にし、Denoise&Threshをかける。（CreateTestData.py）

2.　回答ラインを抽出し、半分の画像になるようにする。（HalfAnsMaker.py）

3.　1に対して、2で作ったデータを貼り付ける。（Ans_Checker.py）

4.　3を用いて、ラインより右側の組織領域を抽出する。(AreaFinder.py)

2016.10.11

以上をすべてこなすものをCreateTestDataに追加

同時に新たにファンクションファイルを作成

FindRed.py：　回答ラインを探す。
OrgorNot.py
