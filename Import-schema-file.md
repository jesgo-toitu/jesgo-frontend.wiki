## スキーマファイルをデータベースに登録

### スキーマアップロード画面からの登録(初回登録時)
1. jesgo-schemaリポジトリの`schema`および`schema_v1.0`フォルダを任意の場所にコピーする
2. `schema`内にある`jesgo.json`は削除しておく
3. `schema`および`schema_v1.0`をまとめ、1つのZIPに圧縮する。  
4. JESGOにログイン後、設定->スキーマ管理 を開き、スキーマアップロードボタンよりZIPをアップロードする

- スキーマアップロードはスキーマのjsonを個別にアップロードすることも可
- バージョン番号は登録済みのものより大きい番号の必要があります

### 参考：API直叩きで登録する方法(基本使用しない)
- jesgo_document_schemaテーブルの全レコードを削除する

- 以下のフォルダにスキーマファイルをコピーする
  ```
  コピー元
  jesgo-frontend/docs/schemaのディレクトリ配下すべて
  コピー先
  jesgo-backend/backendapp/import
  ```

- バックエンドサーバーを起動し、以下のAPIを実行する
   ```
   curl -X POST http://localhost:3000/json2schema
   curl -X POST http://localhost:3000/schemaListUpdate
  ```
 - 登録に成功したファイルは以下のフォルダに移動される
  ```
     jesgo-backend/backendapp/imported
  ```

- 登録のやり直し
  - フォルダをすべて削除して、上記手順を実行する
  ```
    jesgo-backend/backendapp/imported
  ```
