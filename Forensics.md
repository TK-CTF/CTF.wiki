PwnのWikiがかっこよかったので真似した．
以下にいろいろ書いたが，筆者がまだ初心者なので，随時修正する．
# Contents
1. [こころがまえ](#こころがまえ)
2. [Steganography](#Steganography)
3. [ドライブイメージ](#ドライブイメージ)
4. [Wordファイル](#Wordファイル)
5. [Network](#Network)
6. [Memory Dump](#Memory&nbsp;Dump)
7. [Zip](#Zip)
8. [AVI](#AVI)
9. [Tools](#Tools)
10. [Links](#Links)
# こころがまえ
Foren担の人はいろいろな形式のデータファイルを渡されるので，毎回やることが変わるとか変わらないとか．
体系的なまとめとか，とっても作りづらくて，経験値を積むのが一番勉強になる．
解く上で大事なことは以下の通り
- Wikipediaでファイル形式を調べると，わかりやすく正確にまとまっていることがある．**ことがある**．
- RFC <filename> で検索すると，そのファイル形式の規格書みたいなのが出てくる．これを読むのもいい
- ツールに頼りすぎないようにする．binwalkコマンドでzlib compressed dataとか出てきても信用しないこと．
- stringsにかけて何度も出てくる文字で検索したりすること．ヘッダの形式として入れなくちゃいけない文字だったら，そこでファイル形式が割れる．
- データの隅々まで目を通すこと．exiftoolコマンドで出てくる情報にはよくヒントが埋まっている．
- 問題文や，問題名を頼ること．Forensicsの問題をノーヒントで解かせようとすると競技として成り立たないので，問題文や問題名にヒントがあることはよくある．

# Steganography
情報の中に情報を隠すこと  
CTFのSteganographyは，どのツールで開けるのかヒントがあることが多いが，なかったらなかったで困るのでいろいろ試すようにする．  
PNGのInterlaceのアルゴリズムの一つであるAdam7の処理途中でQRコードが出てくる，という問題があった．(SECCON2019のsandstorm)
## 代表的なツール
- Steghide: パスワードを付けて隠すことができる．PNGには対応していない．
- Stepic: 普通のSteganographyをして呉れる．ただし，どうもPython2系を使ってるようで，普通に実行すると文句を言われる．

# ドライブイメージ
イメージファイルが渡されたら，いろいろと試す．  
ex) mount, fls, icat, strings  
やっぱり，一筋縄ではいかなさそうなので，解きまくるしかなさそう  

# Wordファイル
Wordファイルは！ 実は！ zipで圧縮されたxmlだから解凍できます！  
エーーーーーー  

# Network
Wiresharkを使いましょう．これは基本です．  
仕様を理解するか，もしくは調べましょう．  
あと，Rubyとかで自分でパケット通信を書いた方が早いこともあるみたいです．そんなスキルないよT_T  
cURLを使って通信するやつもできるかもしれん  
webの人との境界があいまいなので，話し合おう．

# Memory Dump
## volatility
メモリダンプを読む

# Zip
zlibというライブラリで圧縮・展開ができる．
## zipにパスワードがかかっている
zipのパスワードはブルートフォースアタックで破れると聞いている
## zipが壊れている
central directoryが残っていれば，そこら辺のソフトで修復できる，  
central directoryが壊れていたら，わからない．そもそもそれはzipではない可能性があるので，立ち返ってやり直そう．

# AVI
Windowsの，動画や音楽を一つにまとめるフォーマット．実はWAVEもAVIの一種．   
http://eternalwindows.jp/winmm/mminput/mminput04.html  
http://eternalwindows.jp/winmm/mminput/mminput04.html

# Tools
- tweakPNG: PNGの構造がひとめでわかる！

# Links
https://qiita.com/knqyf263/items/6ebf06e27be7c48aab2e  
https://digitaltravesia.jp/usamimihurricane/webhelp/_RESOURCE/MenuItem/another/anotherAboutSteganography.html  
