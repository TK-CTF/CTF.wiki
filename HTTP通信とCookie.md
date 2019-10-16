## Tool
- OWASP ZAP
## Summary
サイト->サーバー/HTTPリクエスト  
サーバー->サイト/HTTPレスポンス  
### リクエストライン
`GET /31/31-001.php HTTP/1.1`
- メソッド `GET`
- URL(URI) `/31/31-001.php`
- プロトコルバージョン `HTTP/1.1`
### レスポンスライン
`HTTP/1.1 200 OK`
- プロトコルバージョン `HTTP/1.1`
- ステータスコード `200`
- テキストフレーズ `OK`

以下の[ステータスコード]()はよく使われる
- 200 OK
- 301 Moved Permanently
- 302 Found
- 404 Not Found
- 500 Internal Server Error
## HTTPリクエスト
- GET
- POST
- HEAD
- (TRACE)
## ステータスコード一覧
100 Continue
101 Switching Protocols
102 Processing
103 Early Hints
200 OK
201 Created
202 Accepted
203 Non-Authoritative Information
204 No Content
205 Reset Content
206 Partial Content
207 Multi-Status
208 Already Reported
226 IM Used
300 Multiple Choices
301 Moved Permanently
302 Found
303 See Other
304 Not Modified
305 Use Proxy