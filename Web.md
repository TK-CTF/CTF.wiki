# Tool
- Node.js  
- curl  
- Hashpump  
- F12
# Cross-site Scripting(XSS)

# SQL Injection
## テクニック
1. `' OR 0=0 -- `
2. INFORMATION_SCHEMAからusers表の定義を取得
## 影響
1. エラーメッセージ経由の情報漏洩
2. UNION SELECTを用いた情報漏洩
3. 認証回避
4. データ改竄
5. OSコマンドの実行
6. ファイルの読み書き
7. HTTPリクエストにより他のサーバーを攻撃
## 対策
1. 入力値の妥当性検証
2. 静的プレースホルダ
3. (PD0)
4. 詳細なエラーメッセージの抑止
5. データベースの権限設定