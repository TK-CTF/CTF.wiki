## Tools
- [curl](https://github.com/TK-CTF/CTF/wiki/Tools#curl)
## curl
HTTP通信のためのコマンド
- GET `curl [url]`
- POST `curl [url] -X POST -d [data]`
### オプション
- ファイル出力 `-o` `-O`
- プログレスバーを削除 `-Ss`
- Response Header `-I`
- `-I` & HTTP Body `-i`
- `-i` & Request Header `-v`
- `-v`をdump `--trace`
- `--trace`をasciiに変換 `--trace-ascii`
- POST `-X POST`
- データを追加 `-d [data]` `--data [data]`
- `-d`をURLエンコード `--data-urlencode [data]`
- アップロード `-F [form]` `--form [form]`
- Cookieを取得 `-c [file]`
- Cookieを追加 `-b [file]`
- 追加で出力 `-w [data]`
  - ステータスコード `-w '%{http_code}\n'`
- `-d` や `--data-urlencode` をクエリ文字列として付与 `-G` `--get`
- Proxyを指定 `-x`
- Request Headerを追加 `-H`
### 注意
`-d` と `-F` は同時に使用不可