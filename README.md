Arx Fatalisの日本語化です

従来の日本語パッケージ版のパッチやデモ版から日本語テキストと日本語音声を抜き出す方式とは別に、英語テキストを翻訳したものです

なので日本語音声はないのですが割と字幕を出さずに会話することもあるゲームなのでそこは英語音声を聞き取るしかありません

デモから抽出できるならSPEECH.pakをゲームフォルダに置いて音声を日本語指定すれば日本語音声でプレイできます

本日本語化にはarx-libertatisのインストールが必要です

https://arx-libertatis.org/

arx-libertatis-1.2.1-windows.exeをゲームに上書きインストール後、ゲームフォルダ（arx.exe　がある場所）に

ZIPファイル内のlocalisation フォルダと misc フォルダをコピーします

ゲームを起動し、設定の言語選択で「日本語」を選びます

元に戻すにはlocalisationフォルダ内の3つのファイルucredits_japanese.txt、utext_japanese.ini、xtext_japanese_001_arxlibertatis.iniを削除します

miscフォルダ内のarx_default.ttfも削除します（似たようなファイルがあるので注意）

windows11で検証してます


キー操作一覧が載ってる4gamerのサイト

https://www.4gamer.net/patch/demo/data/arx.html

＊＊＊追記＊＊＊

髭匠氏の日本語化を参考に私も挿絵に字幕追加してみました

arx-fatalis-japanese-v1.3を実行後arx-cine-subtitle-patchを当てます

PowerShellでスクリプト実行する必要があります
