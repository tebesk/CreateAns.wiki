### Ans_Checker.py
回答ファイル（赤ラインが引かれているファイル）から情報を引き出し
指定しているファイルに赤ラインを引く。
ファイル上部分の
NEWPATH="ans_area_check"
RAWPATH="dns_thresh"
ANSPATH="ans_area"
の記載を変更する必要がある。

### AreaFinder.py
安藤さんが引いたラインから、回答データ（白黒画像）を作成。
BASE_PATH = "ans_thresh"
NEWPATH="ans_area"
を記入変更する必要がある。

### Denoising.py
cv2.morphologyExを二回かける
その後、左端を切り落とす
以下を記載する必要がある。
img_path = "nntrn"
NEWPATH="denoised"

### HalfAnsMaker.py
回答データを縮小
回答データは単に縮小することができない。
そのため、元画像の回答をできるだけ損なわないように、ひとつなぎの情報となるようにラインを接続

### Img2half.py
画像を単に半分にする。


### thresh.py
画像にThreshold処理を加える。以下の処理を加える
cv2.threshold(img_gray,30,255,cv2.THRESH_TOZERO)





