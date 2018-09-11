ローカルファイル読み込み

`index.ts`
ファイルのできるだけ上
```ts
import fs = require("fs-extra");
```

他の関数と同様

```ts
  app.on("issues.opened", reply_from_bot_repo);
  async function reply_from_bot_repo(context: Context) {
    const reply = fs.readFileSync("ISSUE_REPLY_TEMPLATE.md", "utf8");
    const params = context.issue({body: reply});
    context.github.issues.createComment(params);
  }
```

`package.json`

ライブラリ`fs-extra`を利用するために，依存関係を管理する`dependencies`, `devDependencies`項目を以下のように編集してください．

```json
  "dependencies": {
    "probot": "^7.0.0",
    "fs-extra": "^7.0.0"
  },
  "devDependencies": {
    "@types/fs-extra": "^5.0.4",
    "@types/jest": "^23.1.5",
    "@types/node": "^10.5.2",
    "eslint-plugin-typescript": "^0.12.0",
    "jest": "^23.4.0",
    "nodemon": "^1.17.2",
    "smee-client": "^1.0.2",
    "standard": "^10.0.3",
    "ts-jest": "^23.0.0",
    "typescript": "^2.9.2",
    "typescript-eslint-parser": "^18.0.0"
  },
```

編集し終わったら端末で

```
npm install
```

を実行して，ライブラリのインストールを行います

`ISSUE_REPLY_TEMPLATE.md`

新しく作ってください．
以下は入力の例です．

```md
Hello, This is template reply
```

GitHub上のファイル読み込み

`index.ts`

実行前に`README.md`をGitHubプロジェクトに作成してください

```ts
  app.on("issues.opened", open_readme);
  async function open_readme(context: Context) {
    const options = context.repo({path: "README.md"});
    const res = (await context.github.repos.getContent(options)).data;
    const template = new Buffer(res.content, "base64").toString();
    const params = context.issue({body: template});
    context.github.issues.createComment(params);
  }
```
