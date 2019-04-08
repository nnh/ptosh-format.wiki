# ptosh-format.Rの使い方
## （初回のみ）tidyrパッケージのインストール
ptosh-format.Rの15行目「# install.packages("tidyr")」の、先頭の#を消し、その行のみ実行する。  
実行終了後、先頭に#を追記し元の状態に戻す。    
## 入力ファイルの設定
任意の場所のフォルダ配下に「input」「external」の2フォルダを作成する。  
「input」フォルダに、該当試験に関するcsvファイルを格納する。  
「external」フォルダに、「option.csv」と「sheet.csv」を格納する。  
## パスの書き換え
ptosh-format.Rのソース内で「parent_path」を検索し、最初に出てくる  
parent_path <- "/Users/admin/Desktop/NHOH-R-miniCHP"  
の、ダブルクォーテーション内を「input」「external」の親フォルダのパスに変更する。  
## 処理の実行
R studioであれば、ptosh-format.Rを開いて「Source」をクリックすると処理が実行される。  
## 処理結果
parent_pathに指定したパスの下に「output」フォルダが作成される。さらにその下に「dst」フォルダが作成される。  
「output」フォルダ配下に処理されたデータのcsvファイルが出力される。文字コードはShift-JISとする。  
「dst」フォルダ配下に処理されたデータのバイナリファイルが出力される。このファイルはload関数でデータフレームとしてそのまま取り込むことができる。  
## 注意点
### option.csvとsheet.csvの文字コードについて
option.csvとsheet.csvの文字コードがShift-JISではない場合、処理は異常終了する。  
option.csvは"kOption_csv_fileEncoding", sheet.csvは"kSheet_csv_fileEncoding"で文字コードを指定している。  
該当の変数名を検索し、例えば'kSheet_csv_fileEncoding <- "utf-8"'のように文字コードを書き換える必要がある。  
### 変数名の重複について
sheet.csvで指定された変数名に重複がある場合、処理は中止される。   
parent_pathに指定したパスの下に「variable_list」フォルダが作成され、重複情報が格納されるので、参照の上変数名の重複を除去して処理を再実行する必要がある。  
