## PHP
`/test.php?a=test`
## Tool
- Node.js  
- curl  
- Hashpump  
- F12
## 受動的攻撃
### Same Origin Policy
クライアントスクリプトからまたがったアクセスを以下の条件を満たす場合に制限する
- URLのホスト(FQDN:Fully Qualified Domain Name)が一致している
- スキーム(プロトコル)が一致している  
- ポート番号が一致している  

以下のものではまたがったアクセスを許可されている
- frame/iframe要素
- img要素
- **script要素(JSONP)**
- CSS(InternetExplorer)
- **form要素のaction属性**
### Cross-Origin Resource Sharing(CORS)
XMLHttpRequestを用いて異なるオリジンに相手側の許可なしに送るHTTPリクエストに以下の条件を課す
- メソッドはGET/HEAD/POSTのいずれか
- XMLHttpRequestオブジェクトのsetRequestHeaderメソッドで設定するリクエストヘッダは以下のいずれか
  - Accept
  - Accept-Language
  - Content-Language
  - Content-Type
- Content-Typeヘッダは以下のいずれか
  - `application/x-www-form-urlencoded`
  - `multipart/form-data`
  - `text/plain`

条件を満たさない場合、(相手側の許可を得て)プリフライトリクエストを送る必要がある  
認証情報を含むリクエストの場合、さらに以下の条件を課す  
- XMLHttpRequestオブジェクトのwithCredentialsプロパティがtrue
- レスポンスヘッダとしてAcess-Control-Arrow-Credentials:trueを返す
## Cross-Site Scripting(XSS)
### テクニック
- 属性値(URL)のJavaScriptスキーム
- イベントハンドラ
- script要素内の文字列リテラル
### 影響
- Cookie値の盗み出し(受動的攻撃)  
- 画面の書き換え
- その他のJavaScriptによる攻撃
### 対策
- **要素内容なら`<`と`&`をエスケープ**
- **属性値なら`"`で囲って`<`と`"`と`&`をエスケープ**
- **HTTPレスポンスに文字エンコーディングを明示**
- 入力値の妥当性検証
- X-XSS-Protectionレスポンスヘッダ
- HttpOnly属性
## SQL Injection
### テクニック
- `' OR 0=0 -- `
- INFORMATION_SCHEMAからusers表の定義を取得
### 影響
- エラーメッセージ経由の情報漏洩
- UNION SELECTを用いた情報漏洩
- **認証回避**
- データ改竄
- OSコマンドの実行
- ファイルの読み書き
- HTTPリクエストにより他のサーバーを攻撃
### 対策
- 入力値の妥当性検証
- **静的プレースホルダ**
- (PD0)
- 詳細なエラーメッセージの抑止
- データベースの権限設定
## Cross-Site Request Forgery(CSRF)
### テクニック
- **パスワードの変更**
- 複数のiframeで多段攻撃
### 手順
1. ユーザが罠サイトを閲覧
2. 仕掛けのあるHTMLが正規サイトに攻撃用リクエスト
3. 正規サイトのサーバーを不正操作
### 対策
ユーザの意図したリクエストか確認
- 秘密情報の埋め込み
- パスワード再入力
- Refererのチェック
## URL上でOSコマンドを実行できる脆弱性
### PHP
`/test.cgi?hoge+-piyo`というURLと  
`php test.cgi hoge -piyo`は等価
### Perl
`/test.pl/|ls`というURLと  
`perl test.pl |ls`は等価