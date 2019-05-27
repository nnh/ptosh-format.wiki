# ptosh-format.sasの使い方
##  ptosh-format.sasの保存場所
ptosh-formatプログラムは、このGitHubのptosh-format/program/に格納されておりますので、使用される際はGitHubよりダウンロードしてください。詳細な手順は、[ptosh-format ユーザー利用マニュアル](https://drive.google.com/open?id=1231K2_36DI-GxaMO7TObHgIS1LIOF03ojkiwWHoWpJ8)に記載してありますので、ご参照ください。
##  ファイルパスの設定
SASプログラム内のマクロにて、ファイルの格納場所を自動的に取得する仕様になっております。ただし、ファイルパスが以下の構成を含む必要があるので、実行前にフォルダの階層を確認または設定してください。
* \input\ext\options.csv
* \input\ext\sheets.csv
* \input\rawdata\\(rawdata).csv
* \ptosh-format

options.csvとsheets.csvは左記の通りの名前である必要がありますが、rawdataに関しては自動でデータ取得・データセット名作成を行っています。加えて、プログラム実行前に、sheets.csvの"variable"列に解析に必要な変数名を記入しておいてください。
## プログラムの実行
ptosh-formatのprogramフォルダから、ptosh-format.sasを実行してください。
実行により、programフォルダ以外に以下のフォルダが、ptosh-formatフォルダ内に自動的に作成されます。
* ads - プログラム実行後のデータが出力されます。
* log - プログラム実行時のログが出力されます。
* temp - 作業中のデータを一時的に保管するための仮ファイルです。
##  結果の出力
上記の条件にて実行していただければ、ptosh-formatフォルダ内のadsフォルダに結果が出力されます。症例登録番号を複数持つ可能性のあるAE, COMMITTEES_OPINION, SAE_REPORT等のデータに関してはそれぞれ個別に、それ以外のデータはすべてまとめてptdataという1つのデータとして出力されます。データ変換後のCSV, SASデータセット, 変数情報を記載したコンテンツCSVの3点が1セットとして出力されるので確認してください。その後の解析にデータを使用される際は、adsフォルダから各自で自由にデータ移動させてください。
## 備考
1. Sheets.csvにおいて、ADSの変数名を指定するための変数"variable"には、SAS命名規約に反する文字を含めないでください（例：アンダースコア以外の特殊文字, スペース, 等々）。
2. Sheets.csvにおいて、ラベル付与のために存在する変数"FieldItem#label"に記号"%"が含まれている場合、SASのマクロ誤認防止のため、"percent"に変更されます。