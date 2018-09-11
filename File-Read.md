ローカルファイル読み込み

`index.ts`

```ts
import fs = require("fs-extra");
```

```ts
  async function reply_from_bot_repo(context: Context) {
    const reply = fs.readFileSync("ISSUE_REPLY_TEMPLATE.md", "utf8");
    const params = context.issue({body: reply});
    context.github.issues.createComment(params);
  }
```

`package.json`

```json
  "dependencies": {
    "probot": "^7.0.0",
    "fs-extra": "^7.0.0"
  },
  "devDependencies": {
    "@types/fs-extra": "^5.0.4",
    "@types/node": "^10.5.5",
    "jest": "^22.4.3",
    "nodemon": "^1.17.2",
    "smee-client": "^1.0.2",
    "standard": "^10.0.3",
    "typescript": "^2.9.2"
  },
```

`ISSUE_REPLY_TEMPLATE.md`

```md
Hello, This is template reply
```

GitHub上のファイル読み込み

`index.ts`

```ts
  async function open_readme(context: Context) {
    const options = context.repo({path: "README.md"});
    const res = (await context.github.repos.getContent(options)).data;
    const template = new Buffer(res.content, "base64").toString();
    const params = context.issue({body: template});
    context.github.issues.createComment(params);
  }
```