# サーバインストール手順

手順3までは一度だけ行う必要があります。  
手順4,5は起動の度に実行をしてください。

## 1. Node.js, npmインストール
### 既にインストール済の場合は飛ばしてください。
1. [http://nodejs.org/](http://nodejs.org/) から自環境に合わせLTS版(~~16.13.2~~16.20.2)のインストーラーをダウンロードしてください。
1. インストーラーを実行し、デフォルト設定のままインストールを行います。
1. コマンドプロンプトを起動し、```node --version```を入力してインストールされていることを確認します。
1. 同様に```npm --version```を入力し、npmも同時にインストールされていることを確認してください。

## 2. postgresqlインストール
### 既にインストール済の場合は飛ばしてください。
1. [https://www.enterprisedb.com/downloads/postgres-postgresql-downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) から自環境に合わせ最新版(14.1)のインストーラーをダウンロードしてください。
1. インストーラーを実行し、パスワード以外はデフォルト設定のままインストールを進めてください。パスワードは```12345678```に設定してください。
1. pgAdmin4を起動し、ログインできることを確認してください(ユーザ：postgres パスワード：12345678)

## 3. フロントエンド、バックエンドそれぞれの起動準備
1. フロントエンド、バックエンドそれぞれのリポジトリをクローンし、masterブランチを選択してください。  
    - [フロントエンドリポジトリURL](https://github.com/jesgo-toitu/jesgo-frontend)
    - [バックエンドリポジトリURL](https://github.com/jesgo-toitu/jesgo-backend)
1. クライアントとサーバが別の場合、フロントエンド側の```src\common\Const.ts```内、```const END_POINT```の値をサーバアドレスに書き換えてください。
1. バックエンドローカルリポジトリ直下のDBディレクトリにある`01_create.sql`, `02_insert.sql`を順次データベースへ適用してください。
	- SQLはpgAdmin4に貼り付けて実行してください
	- 01_create.sql内にある`CREATE DATABASE`の部分は先に個別に実行してください。(他のクエリを含んでいるとエラーになります)
	- **CREATE DATABASEでjesgo_dbを作成後、pgAdmin4の左ペインを更新してjesgo_dbを表示＆選択→クエリツールを起動し、クエリがjesgo_dbで実行されるようにします**
	- SQLの上部にある`\c jesgo_db;`は不要ですので、除いてから実行してください
1. 以下の手順でPowershellを使用して暗号鍵を生成してください(現時点では実際に復号が行われていないため、手持ちのキーペアがあれば流用して頂いても大丈夫です)。
    ```
    # 暗号鍵を使用する部分に関しては現在実装中のため、鍵生成の手順が変更されることがあります。
    ssh-keygen.exe -q -t rsa -b 4096 -C '""' -N '""' -f private.key
    ```
1. 上記で作成した```private.key.pub```を```public.key```にリネームしてください。
1. ```private.key```,```public.key```をバックエンド側の```backendapp/config/keys/```に配置してください。(keysフォルダは手動で作成)
1. postgresqlに別のパスワードが設定されている場合はバックエンド側の```backendapp\config\config.json```内、```password```の値を書き換えてください。
1. フロントエンドローカルリポジトリ直下で以下のコマンドを入力してください。
    ```
    npm ci
    npm run build
    ```
1. バックエンドローカルリポジトリ直下で以下のコマンドを入力してください。
    ```
    npm ci
    npx tsc または npm run build
    ```

## 4. フロントエンド、バックエンドそれぞれの起動
1. フロントエンドローカルリポジトリ直下で以下のコマンドを入力してください。
    ```
    npm run dev-start
    ```
1. バックエンドローカルリポジトリ直下で以下のコマンドを入力してください。
    ```
    npm run dev-start
    ```
1. [http://localhost:3030/login](http://localhost:3030/login) でログインページにアクセスできます。  
ユーザ名、パスワードはそれぞれ```systemuser```,```systempassword```を入力してください。

1. サーバ終了時には手順5を実行してください。

## 5. フロントエンド、バックエンドそれぞれの終了
1. フロントエンドで開いているコマンドプロンプト上でCtrl+Cを入力し、Yを入力してください。
1. バックエンドで開いているコマンドプロンプト上でCtrl+Cを入力してください。

## 6. スキーマファイルの登録
初回導入時はスキーマが登録されていないため、以下を参考にしてスキーマを登録してください  
[スキーマファイルをデータベースに登録](https://github.com/jesgo-toitu/jesgo-frontend/wiki/Import-schema-file)