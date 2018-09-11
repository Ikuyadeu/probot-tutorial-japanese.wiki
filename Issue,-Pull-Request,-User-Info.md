`index.ts`

`context.github.issues.get`でGitHub上の情報を取得することができます．

```ts
  async function for_thanks(context: Context) {
    const issue = (await context.github.issues.get(context.issue())).data;
    issue (issue.user != null){
      const user = issue.user.login;
      const reply = `@${user} thank you for your issue!`;
      const params = context.issue({body: reply});
      context.github.issues.createComment(params);
    }
  }
```