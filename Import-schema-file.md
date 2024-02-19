## スキーマファイルをデータベースに登録

### 追記
スキーマアップロード機能が追加されたため、以下の操作は行わずにスキーマアップロード画面よりアップロードしてください

### α版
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
