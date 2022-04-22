## 接続先設定

- 導入環境により接続先設定が必要なファイル

### バックエンドサーバー接続先
- jesgo-frontend/src/common/Const.ts
```TypeScript
export const END_POINT = 'http://localhost:3000/';`
```

### データベース接続先
- /jesgo-backend/backendapp/config/development/index.ts
- /jesgo-backend/backendapp/backendapp/config/production/index.ts
- /jesgo-backend/backendapp/config/staging/index.ts

```TypeScript
const devVariables: EnvVariables = {
  database: 'jesgo_db',
  user: 'postgres',
  password: '12345678',
  host: 'localhost',
  port: 5432,
  passwordSalt: 'abcde',
  privateKey: _privateKey,
  publicKey: _publicKey,
};
```