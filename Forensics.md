# Steganography
情報の中に情報を隠すこと  
ex)画像の中にテキスト，画像の中に画像  
様々な手法がある．
これが曲者．断言はできないが，バリエーション豊かなので，いろんなツールを使えるようにならなきゃいけない．zipを見るやつとか画像のsteganographyを解析する専用のツールとか．  
解きまくるのが一番いいんじゃないかな．（自分でツール作れるようになりたいよね．）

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

# Memory Dump
## volatility
メモリダンプを読む

# Zip
## zipにパスワードがかかっている
zipのパスワードはブルートフォースアタックで破れると聞いている
## zipが壊れている
central directoryが残っていれば，そこら辺のソフトで修復できる，  
central directoryが壊れていたら，わからない．バイナリを読むしかないのか？

# AVI
Windowsの，動画や音楽を一つにまとめるフォーマット．実はWAVEも似たようなもの．  
http://eternalwindows.jp/winmm/mminput/mminput04.html  
http://eternalwindows.jp/winmm/mminput/mminput04.html

# Links
https://qiita.com/knqyf263/items/6ebf06e27be7c48aab2e  
https://digitaltravesia.jp/usamimihurricane/webhelp/_RESOURCE/MenuItem/another/anotherAboutSteganography.html  
