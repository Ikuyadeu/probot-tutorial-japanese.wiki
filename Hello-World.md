# Hello World

最初に作るアプリケーションは「Hello World」を表示するプログラムにしましょう．具体的にはコメントで「Hello, World!」という文字列を表示するだけの単純なアプリケーションを，開発環境と本番環境でそれぞれ作成します．

Probotアプリは[Node.js module](https://nodejs.org/api/modules.html)の一つであり関数を記述することによって動作します:
最初に作成される`index.ts`ソースコードは以下のようなものです．

```ts
export = (app: Application) => {
  // ここにソースコードを書きます
}
```

`app` は[`Application`](https://probot.github.io/api/latest/classes/application.html)のパラメータであり，GitHubへのアクセスを行うことができます.

`app.on`は[GitHubによるwebhookイベントの受け取り](./webhooks.md)を行います,`app.on`はGitHubじょうで起きたイベントを取得することができます．今回はGitHub上でissueが作成されたときのイベントである`issues.opened`を取得しています．

```ts
export = (app: Application) => {
  app.on("issues.opened", async (context) => {
    // 新しいissueが開かれたときの動作
    app.log(context.payload);
  });
};
```

`context`はイベントに関するすべての情報とイベントに応答するための要素を含んでいます．`context.github`は認証されたGitHubクライアントで[make API calls]([[GitHub Api]])
The `context` passed to the event handler includes everything about the event that was triggered, as well as some helpful properties for doing something useful in response to the event. `context.github` is an authenticated GitHub client that can be used to [make API calls](./github-api.md), and allows you to do almost anything programmatically that you can do through a web browser on GitHub.

Here is an example of an autoresponder app that comments on opened issues:

```ts
export = (app: Application) => {
  app.on("issues.opened", async (context) => {
    // `context`はGitHubAPIからイベントの情報を抽出します
    // GitHub API calls.からは以下のような情報が得られます:
    //   {owner: 'yourname', repo: 'yourrepo', number: 123, body: 'Hello World!}
    const params = context.issue({body: "Hello World!"});

    // issueにコメントを投稿
    return context.github.issues.createComment(params).then(() => { return; });
  });
};
```

To get started, you can use the instructions for [Developing an App](https://probot.github.io/docs/development/) or remix this 'Hello World' project on Glitch:

[![Remix on Glitch](https://cdn.glitch.com/2703baf2-b643-4da7-ab91-7ee2a2d00b5b%2Fremix-button.svg)](https://glitch.com/edit/#!/remix/probot-hello-world)

Don't know what to build? Browse the [