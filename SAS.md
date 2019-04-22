# ptosh-format.sasの使い方
##  ptosh-format.sasの保存場所
ptosh-format.sasはデータ科学室フォルダ内の以下のパスに、ptosh-formatフォルダのセットとして保存してあります。
* \\ARONAS\Projects\NMC データ科学室\SAS\ptosh-format

使用される際は、ptosh-formatフォルダをコピー・移動の上、program内のプログラムから実行をお願いいたします。
ちなみに、ptosh-format内は以下の4フォルダから構成されています。
* ads - プログラム実行後のデータが出力されます。
* log - プログラム実行時のログが出力されます。
* program - プログラムが格納されています。
* temp - 作業中のデータを一時的に保管するための仮ファイルです。
##  ファイルパスの設定
SASプログラム内のマクロにて、ファイルの格納場所を自動的に取得する仕様になっております。ただし、ファイルパスが以下の構成を含む必要があるので、実行前にフォルダの階層を確認または設定してください。
* \input\ext\option.csv
* \input\ext\sheet.csv
* \input\rawdata\\(rawdata).csv
* \ptosh-format
[trialフォルダ]

├── input

│      ├── ext
│      │      ├── option.csv
│      │      └── sheet.csv
│      └── rawdata
│               └── rawdata
└── ptosh-format
         ├── ads
         │      ├── 統計解析用のデータセット（オブジェクト）
         │      ├── 統計解析用のデータセット（csvファイル）
         │      ├── データセットの変数情報を記載したコンテンツデータ
         │      └── variable_duplicated.csv（sheet.csvのvariable列の値に重複が存在した場合のみ）
         ├── log
         │      └── ptosh-format.sasのログ
         ├── program
         │      └── ptosh-formatプログラムファイル
         └── temp
                  └── 作業中のデータを一時的に保管するための仮ファイル
option.csvとsheet.csvは左記の通りの名前である必要がありますが、rawdataに関しては自動でデータ取得・データセット名変更を行っています。
##  結果の出力
上記の条件にて実行していただければ、ptosh-formatフォルダ内のadsフォルダに結果が出力されます。症例登録番号を複数持つ可能性のあるAE, COMMITTEES_OPINION, SAE_REPORTに関してはそれぞれ個別に、それ以外のデータはすべてまとめてptdataという1つのデータとして出力されます。それぞれの項目に対し、データ変換後のCSV, データ変換後のSASデータセット, 変数情報を記載したコンテンツCSVの3点が出力されるので確認してください。その後の解析にデータを使用される際は、adsフォルダから各自で自由にデータ移動させてください。

## 備考
1. Sheet.csvにおいて、ラベル付与のために存在する変数"FieldItem#label"に記号"%"が含まれている場合、SASのマクロ誤認防止のため、"percent"に変更されます。