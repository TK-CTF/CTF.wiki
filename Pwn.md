どうもこんばんは。あったかい緑茶が飲みたくなる季節になってきましたね。

今回は、僕の担当分野のPwn(Exploit)を紹介したいと思います。

# Pwnとは
そもそもPwnって何かってとこからいきますね。

Pwnではだいたい主催者側のサーバーにアクセスして、そこにある実行可能ファイルをクラックし、最後にroot権限を奪取してflagを手に入れるということをやってます。

自分はまだ全然問題を解いていないのであんま言い切れないですけど…

# 必要となる知識
必要そうな知識を紹介していきます

まず、CTF全般に言えることですがコンピューターがどのように動くか、つまりコンピューターの設計は知っておいた方がいいと思います。
Rev同様、基本はアセンブラ言語と向き合うことになるので、そこら辺の知識があれば理解がしやすくなるかと。

あとはLinuxのコマンドやsystemcallとかアセンブラ・C言語・pythonとかは使える方がいいです。
というかWriteupとか見てるとそこら辺の知識は自明としているので僕が云々言う前に身についてると思います。
gdb(-peda)とかpwntoolsとかのツールも使えるようになっておきたいところです。

最後に、実行可能ファイルの知識ですね。

Pwnでメインとなるのは実行可能ファイルをクラックするところなので、
その詳細な知識は欲しいです。
詳細、といってもリンカ・ローダまでは追わなくていいです。
概念として知っていれば。
大事なのはメモリマップとかセキュリティ機構とかですね。
そこらへんはGoogle先生を活用しつつ、問題を解いていけば何とかなると思います。
あと、secconでは(多分)ELF形式の実行可能ファイルが渡されるので、Windowsの方はあんまりやんなくてもいいです。

# 参考サイト
え、これ問題解説とか具体的に何やってるかとか書いた方がいいの？

取り敢えず良し悪しは分からないですが僕が今勉強してるサイトを載せときます。

[ksnctf](http://ksnctf.sweetduet.info/)

問題があります。
配点が鬼高いのがPwnの問題です。

[A painter and a black cat](https://raintrees.net/projects/a-painter-and-a-black-cat/wiki/CTF_Pwn)

Pwnの知識を割と体系的に学べると思います。
一部内容が未完成ですが、何を知ればよいのかがかるのは大事かと。

[The Linux Kernel](http://archive.linux.or.jp/JF/JFdocs/The-Linux-Kernel.html#toc1)

Linuxカーネルの概要がサッと学べます。
暇があれば読んでおいて損はないかも。
ただ、結構専門用語使っているので、何も知らない状態では結構大変かも。

# 自分用メモ・コマンド集
## ssh 
ログイン `$ssh user@host (-p portnumber)`

ダウンロード `$scp user@host:/host/path /local/path`

## gdb
大体ももテクからの引用

実行 `(gdb) start/run` mainでとまる/とまらない

　breakpointまで処理の継続で`c`、breakpoint or 関数の終了まで継続の`fin`、特定のアドレスまで継続の`u *func+num/address`等がある


一命令実行 `(gdb) si/ni` 関数に入る/入らない

　`(gdb) record` しておくと `(gdb) rsi/rni` で巻き戻せる(reverse-si/ni)

ジャンプ `(gdb) jump *func+num/address` eipを変える

レジスタ表示 `(gdb) i r $esp` レジスタ複数指定可能、指定がないと全部

機械語表示 `(gdb) disas function` 無指定でeipのいるfunctionになる。

ブレークポイント `(gdb) (b *func+num/address)/(i b)/(d num)` set/display/delete tbでsetすると一回で消える

　ウォッチポイントやsyscallポイントもある

メモリ表示  `(gdb) x/nwx $esp` esp以降nword(4bite)を16進数(x)で defaultは$eip　x→iで命令を表示する。defaultは$pc(直後の命令)

メモリ書き換え `(gdb) set {int/char}address = num/'char'` ワード単位/バイト単位

メモリマップ `(gdb) i proc map`

## readelf

ELFヘッダ `-h`

セグメント(プログラム？)ヘッダ `-l` ローダがつかうらしい

セクションヘッダ `-S`

n番目のセクションをダンプ `-xn` ちなみに後述のように名前でも可能

.rel何とかセクション `-r` 動的リンク、共有ライブラリとかでつかう

ローダ・リンカ？を表示 `-p .interp`

共有ライブラリ・シンボルを表示 `-p .dynstr`

pltの参照先 `-x .plt.got` アドレステーブル

## objdump

基本 `objdump -M intel a.out`

plt表示 `-d -j .plt` 動的リンクされた関数のラッパー
機械語表示 `-d -j .text` -dはdisasの略

## 遅延リンク
* Partial RELRO

共有ライブラリの関数が呼び出された一回目で.plt.gotが設定される

.pltがそれを参考にしてjumpする

.plt.gotを書き換えれば任意の関数にjumpさせられるのでは?
→NXbitによってセクションごとに権限付与・Full RELROによって遅延リンクを止め.gotを参照することで対策

## セキュリティ機構
Full RELRO : 実行時にリンクする(共有ライブラリのアドレスを.pltに教える)。ちょい実行時に時間が

ASLR : スタック・ヒープ・共有ライブラリのアドレスがランダムになる

PIE : 実行可能ファイルのベースアドレスがランダムになる

ASCII-armor : 共有ライブラリのアドレスが0x00を含むようになる。メモリ書き換えの阻止のためらしい

SSP : canaryでスタックバッファオーバーフローを防ぐ

