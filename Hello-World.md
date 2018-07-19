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

`context`はイベントに関するすべての情報とイベントに応答するための要素を含んでいます．`context.github`はGitHubクライアントで[API呼び出しの作成]([[GitHub Api]])に利用することができます．これを利用することでブラウザを通してGitHubでできる動作のほとんどをProbotで行えます．

下の例はissueに自動的にコメントを返信する例です:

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

下はJavaScriptで実装，デプロイしたバージョンです．
[![Remix on Glitch](https://cdn.glitch.com/2703baf2-b643-4da7-ab91-7ee2a2d00b5b%2Fremix-button.svg)](https://glitch.com/edit/#!/remix/probot-hello-world)

次の[[Development]]では実際にアプリケーションを作成してみます．


もし何を実装すればわからないときは[アイディアリスト](https://github.com/probot/ideas/issues)を見てみましょう！
