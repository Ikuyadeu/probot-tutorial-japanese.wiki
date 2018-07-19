# GitHubとの連携

Probotは[GitHub Apps](https://developer.github.com/apps/)を利用しています．`app`はGitHubで動作するユーザーやオーガナイズとしてのアプリのクラスです．`app`にはインストールされたリポジトリへのアクセス権や編集権がAPIを通して渡されています.
(例 [Issueへのコメント](https://developer.github.com/v3/issues/comments/#create-a-comment) or [状態の管理](https://developer.github.com/v3/repos/statuses/#create-a-status))

作成した`app`GitHubクライアントにアクセスし，APIを呼び出すことができます．
利用できるAPIの形式は[GitHub REST API](https://developer.github.com/v3/)と[GitHub GraphQL API](https://developer.github.com/v4/)です．

## REST API

`context.github`は[`@octokit/rest` Node.js module](https://github.com/octokit/rest.js)のインスタンスで，[GitHub REST API](https://developer.github.com/v3/)を利用できます．これらを利用することでブラウザ上でできるGitHubでの操作のほとんどを行うことができます．

下記はissue作成に対して自動返信するアプリの例です:

```ts
export = (app: Application) => {
  app.on("issues.opened", async (context) => {
    // `context`はGitHubAPIを通してイベントから除法を抽出します，
    // 得られる情報は:
    //   {owner: 'yourname', repo: 'yourrepo', number: 123, body: 'Hello World!}
    const params = context.issue({body: "Hello World!"});

    // issueにコメントを投稿
    return context.github.issues.createComment(params).then(() => { return; });
  });
};
```

[API docs](https://octokit.github.io/rest.js/) にGitHubと連携して行えることが記述されています．
いくつかのendpointはまだGitHub Appsでは利用できません，[可能なendpoint](https://developer.github.com/v3/apps/available-endpoints/)を確認ください．

## GraphQL API

> **注目!** GraphQLはProbotでお試し版としてProbotでサポートされています．もし改善アイディアがあれば[教えてください](https://github.com/probot/probot/issues/476)．

`context.github.query`を使ってリクエストを[GitHub GraphQL API](https://developer.github.com/v4/)に送ってみましょう．

下記は同じくissue作成への自動返信アプリの例でGraphQLを利用しています．

```ts
// GraphQLクエリによるコメント追加
const addComment = `
  mutation comment($id: ID!, $body: String!) {
    addComment(input: {subjectId: $id, body: $body}) {
      clientMutationId
    }
  }
`;

export = (app: Application) => {
  app.on("issues.opened", async (context) => {
    // コメントをissueに投稿
    context.github.query(addComment, {
      body: "Hello World",
      id: context.payload.issue.node_id,
    });
  });
};
```

[GitHub GraphQL API docs](https://developer.github.com/v4/)に更に詳しく書いてあります

## 認証されていないイベント

[Webhookイベントの受け取り]([[Webhooks]])では `context.github` は *普通* 認証されたクライアントです, ただし例外もあります:

- [`installation.deleted`](https://developer.github.com/v3/activity/events/types/#installationevent) - The installation was _just_ deleted, so we can't authenticate as the installation.

- [`marketplace_purchase`](https://developer.github.com/v3/activity/events/types/#marketplacepurchaseevent) - The purchase happens before the app is installed on an account.

`context.github`でサポートされたイベントは [authenticated as the GitHub App](https://developer.github.com/apps/building-github-apps/authenticating-with-github-apps/#authenticating-as-a-github-app)を参照ください

## GitHub Enterprise

GitHub EnterpriseでProbotを利用したい場合は，`.env`ファイルの環境変数`GHE_HOST`を下記のように設定してください．

```env
GHE_HOST=fake.github-enterprise.com
```

> GitHub AppsはGitHub Enterprise 2.12 の [early access technical preview](https://developer.github.com/enterprise/2.12/apps/)で利用可能です．GitHub Enterprise 2.13では完全に利用可能です．