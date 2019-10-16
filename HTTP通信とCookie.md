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
| **1xx** | **Informational** | **2xx** | **Success** | **3xx** | **Redirection** |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 100 | Continue | 200 | OK | 300 | Multiple Choices |
| 101 | Switching Protocols | 201 | Created | 301 | Moved Permanently |
| 102 | Processing | 202 | Accepted | 302 | Found |
| 103 | Early Hints | 203 | Non-Authoritative Information | 303 | See Other |
||| 204 | No Content | 304 | Not Modified |
||| 205 | Reset Content | 305 | Use Proxy |
||| 206 | Partial Content | 307 | Temporary Redirect |
||| 207 | Multi-Status | 308 | Permanent Redirect |
||| 208 | Already Reported |
||| 226 | IM Used |
| **4xx** | **Client Error** | **5xx** | **Server Error** |
| 400 | Bad Request | 500 | Internal Server Error |
| 401 | Unauthorized | 501 | Not Implemented |
| 402 | Payment Required | 502 | Bad Gateway |
| 403 | Forbidden | 503 | Service Unavailable |
| 404 | Not Found | 504 | Gateway Timeout |
| 405 | Method Not Allowed | 505 | HTTP Version Not Supported |
| 406 | Not Acceptable | 506 | Variant Also Negotiates |
| 407 | Proxy Authentication Required | 507 | Insufficient Storage |
| 408 | Request Timeout | 508 | Loop Detected |
| 409 | Conflict | 509 | Bandwidth Limit Exceeded|
| 410 | Gone | 510 | Not Extended |
| 411 | Length Required | 511 | Network Authentication Required |
| 412 | Precondition Failed |
| 413 | Payload Too Large |
| 414 | URI Too Long |
| 415 | Unsupported Media Type |
| 416 | Range Not Satisfiable |
| 417 | Expectation Failed |
| 421 | Misdirected Request |
| 422 | Unprocessable Entity |
| 423 | Locked |
| 424 | Failed Dependency |
| 425 | Too Early |
| 426 | Upgrade Required |
| 428 | Precondition Required |
| 429 | Too Many Requests |
| 431 | Request Header Fields Too Large |
| 451 | Unavailable For Legal Reasons |