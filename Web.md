## Introduction
### Tools
- Python 3.7.4
- Node.js 10.16.3
- curl
- Hashpump(?)
- F12(?)
- Wireshark 3.0.5
### Frequently-Asked
1. [SQL Injection](https://github.com/TK-CTF/CTF/wiki/Web#sql-injection)
2. [Remote Code Execution(RCE)](https://github.com/TK-CTF/CTF/wiki/Web#remote-code-executionrce)
3. [Cross-Site Scripting(XSS)](https://github.com/TK-CTF/CTF/wiki/Web#cross-site-scriptingxss)
4. [OS Command Injection](https://github.com/TK-CTF/CTF/wiki/Web#os-command-injection)
5. [Server-Side Request Forgery(SSRF)](https://github.com/TK-CTF/CTF/wiki/Web#server-side-request-forgery)
6. [Local/Remote File Inclusion](https://github.com/TK-CTF/CTF/wiki/Web#localremote-file-inclusion)
7. [Insecure Deserialization](https://github.com/TK-CTF/CTF/wiki/Web#insecure-deserialization)
8. [Server-Side Template Injection](https://github.com/TK-CTF/CTF/wiki/Web#server-side-template-injection)
9. [Directory Traversal](https://github.com/TK-CTF/CTF/wiki/Web#directory-traversal)
- [Prototype Pollution Attack](https://github.com/TK-CTF/CTF/wiki/Web#prototype-pollution-attack)
- [Race Condition](https://github.com/TK-CTF/CTF/wiki/Web#race-condition)
- [XML External Entity(XXE)](https://github.com/TK-CTF/CTF/wiki/Web#xml-external-entityxxe)
- [Directory Brute-Force Attack](https://github.com/TK-CTF/CTF/wiki/Web#directory-brute-force-attack)
- [CSS Injection](https://github.com/TK-CTF/CTF/wiki/Web#css-injection)
- [Hash length extension Attack](https://github.com/TK-CTF/CTF/wiki/Web#hash-length-extension-attack)
- [LDAP Injection](ldap-injection)

5~8 \-については要確認
### 入力の種類とそれにまつわる脆弱性
- HTMLソースコード{F12}
- HTTPリクエスト{Python}
- データアップロード[DoS][[Remote Code Execution(RCE)](https://github.com/TK-CTF/CTF/wiki/Web#remote-code-executionrce)]
- URL
  - ファイル名
  - クエリ文字列
- Cookie{F12}
- テキストエリア
  - パスワード
  - URL
- ボタン
### 出力の種類とそれにまつわる脆弱性
- HTMLソースコード{F12}
- HTTPレスポンス{Python}
- データダウンロード[[Cross-Site Scripting(XSS)](https://github.com/TK-CTF/CTF/wiki/Web#cross-site-scriptingxss)]
- 画面[[Cross-Site Scripting(XSS)](https://github.com/TK-CTF/CTF/wiki/Web#cross-site-scriptingxss)]
- エラー
  - alert[[Cross-Site Scripting(XSS)](https://github.com/TK-CTF/CTF/wiki/Web#cross-site-scriptingxss)]
### 外部とのやりとりの種類とそれにまつわる脆弱性
- Remote Data Base(RDB)[[SQL Injection](https://github.com/TK-CTF/CTF/wiki/Web#sql-injection)]
- Shell[[OS Command Injection](https://github.com/TK-CTF/CTF/wiki/Web#os-command-injection)]
- メール[Mail Header Injection]
- ファイル[[Directory Traversal](https://github.com/TK-CTF/CTF/wiki/Web#directory-traversal)]
### 重要な処理にまつわる脆弱性
- [Cross-Site Request Forgery(CSRF)](https://github.com/TK-CTF/CTF/wiki/Web#cross-site-request-forgerycsrf)
### Injection系
データの終端を示す記号を混入させる手法

| 名前 | インターフェース | 手法 | データの終端 |
|:-:|:-:|:-:|:-:|
| Cross-Site Scripting(XSS) | HTML | JavaScriptなどの注入 | `<` `"` など |
| HTTP Header Injection | HTTP | HTTPヘッダの注入 | 改行 |
| SQL Injection | SQL | SQL文の注入 | `'` など |
| OS Command Injection | Shell |コマンドの注入 | `;` `&` など |