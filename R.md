# ptosh-format.Rの使い方
## （初回のみ）tidyrパッケージのインストール
ptosh-format.Rの15行目「# install.packages("tidyr")」の、先頭の#を消し、その行のみ実行する。  
実行終了後、先頭に#を追記し元の状態に戻す。    
## 入力ファイルの設定とパスの書き換え
任意の場所のフォルダ配下に「input」「external」の2フォルダを作成する。  
「input」フォルダに、該当試験に関するcsvファイルを格納する。  
「external」フォルダに、「option.csv」と「sheet.csv」を格納する。  
ソース内で「parent_path」を検索し、最初に出てくる  
parent_path <- "/Users/admin/Desktop/NHOH-R-miniCHP"  
の、ダブルクォーテーション内を「input」「external」の親フォルダのパスに変更する。  
## 処理の実行
R studioであれば、Ptosh-format.Rを開いて「Source」をクリックすると処理が実行される。  
parent_pathに指定したパスの下に「output」フォルダが作成される。さらにその下に「dst」フォルダが作成される。  
「output」フォルダ配下に処理されたデータのcsvファイルが出力される。文字コードはShift-JISとする。  
「dst」フォルダ配下に処理されたデータのバイナリファイルが出力される。このファイルはload関数でデータフレームとしてそのまま取り込むことができる。  

