# Webhooksの受け取り

[GitHub webhooks](https://developer.github.com/webhooks/)はGitHubで行われるイベント(プッシュ，issueやpull requestの作成・編集・終了・マージ，コメントの投稿など)によって起動することができます．

`app.on`を利用することでこれらのGitHub webhookイベントを受け取ることができます:

```ts
export = (app: Application) => {
  app.on("push", async (context) => {
    // ソースコードがプッシュされたイベントを取得
    app.log(context);
  });
};
```

プロボットは[GitHub webhook events](https://developer.github.com/webhooks/#events)を受け取ることができます． `context`オブジェクトは起動したイベントの情報を格納しており，そのなかの`context.payload`はGitHubからのペイロード情報が格納されています．

多くのイベントは「アクション」をもっています．例えば[`issues`](https://developer.github.com/v3/activity/events/types/#issuesevent)イベントがもっているアクションは`assigned`, `unassigned`, `labeled`, `unlabeled`, `opened`, `edited`, `milestoned`, `demilestoned`, `closed`, and `reopened`です．もし，特定のアクションのみを取得したい場合は`.`を利用しましょう．

```ts
export = (app: Application) => {
  app.on("issues.opened", async (context) => {
    // issueが作成(open)されたイベントを取得
  });
};
```

複数のイベントを取得したい場合は`app.on`の中に取得したいイベントのリストを記述しましょう:

```ts
export = (app: Application) => {
  app.on(["issues.opened", "issues.edited"], async (context) => {
    // issueが作成，または編集されたイベントを取得
    app.log(context);
  });
};
```

ワイルドカード (`*`) を使うことですべてのイベントを取得することもできます:

```ts
export = (app: Application) => {
  app.on(`*`, async (context) => {
    context.log({event: context.event, action: context.payload.action});
  });
};
```

[GitHub webhook documentation](https://developer.github.com/webhooks/#events)にはさらにアプリケーションで行える情報が記述されています．

次の[[GitHub API]]ではさらにGitHub APIを使った動作を実装します．
