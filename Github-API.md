# GitHubとの連携

Probotは[GitHub Apps](https://developer.github.com/apps/)を利用しています．`app`はGitHubで動作するユーザーやオーガナイズとしてのアプリのクラスです．`app`にはインストールされたリポジトリへのアクセス権や編集権がAPIを通して渡されています.
(例 [Issueへのコメント](https://developer.github.com/v3/issues/comments/#create-a-comment) or [状態の管理](https://developer.github.com/v3/repos/statuses/#create-a-status))

作成した`app`GitHubクライアントにアクセスし，APIを呼び出すことができます．
利用できるAPIの形式は[GitHub REST API](https://developer.github.com/v3/)と[GitHub GraphQL API](https://developer.github.com/v4/)です．

## REST API

`context.github` is an instance of the [`@octokit/rest` Node.js module](https://github.com/octokit/rest.js), which wraps the [GitHub REST API](https://developer.github.com/v3/) and allows you to do almost anything programmatically that you can do through a web browser.

Here is an example of an autoresponder app that comments on opened issues:

```ts
export = (app: Application) => {
  app.on("issues.opened", async (context) => {
    // `context` extracts information from the event, which can be passed to
    // GitHub API calls. This will return:
    //   {owner: 'yourname', repo: 'yourrepo', number: 123, body: 'Hello World!}
    const params = context.issue({body: "Hello World!"});

    // Post a comment on the issue
    return context.github.issues.createComment(params).then(() => { return; });
  });
};
```

See the [full API docs](https://octokit.github.io/rest.js/) to see all the ways you can interact with GitHub. Some API endpoints are not available on GitHub Apps yet, so check [which ones are available](https://developer.github.com/v3/apps/available-endpoints/) first.

## GraphQL API

> **Heads Up!** GraphQL support in Probot is currently a preview feature and this interface could change in a future releases without notice. [Let us know](https://github.com/probot/probot/issues/476) if you have any feedback or ideas to improve GraphQL support.

Use `context.github.query` to make requests to the [GitHub GraphQL API](https://developer.github.com/v4/).

Here is an example of the same autoresponder app from above that comments on opened issues, but this time with GraphQL:

```ts
// GraphQL query to add a comment
const addComment = `
  mutation comment($id: ID!, $body: String!) {
    addComment(input: {subjectId: $id, body: $body}) {
      clientMutationId
    }
  }
`;

export = (app: Application) => {
  app.on("issues.opened", async (context) => {
    // Post a comment on the issue
    context.github.query(addComment, {
      body: "Hello World",
      id: context.payload.issue.node_id,
    });
  });
};
```

Check out the [GitHub GraphQL API docs](https://developer.github.com/v4/) to learn more.

## Unauthenticated Events

When [receiving webhook events](./webhooks.md), `context.github` is _usually_ an authenticated client, but there are a few events that are exceptions:

- [`installation.deleted`](https://developer.github.com/v3/activity/events/types/#installationevent) - The installation was _just_ deleted, so we can't authenticate as the installation.

- [`marketplace_purchase`](https://developer.github.com/v3/activity/events/types/#marketplacepurchaseevent) - The purchase happens before the app is installed on an account.

For these events, `context.github` will be [authenticated as the GitHub App](https://developer.github.com/apps/building-github-apps/authenticating-with-github-apps/#authenticating-as-a-github-app) instead of as a specific installation.

## GitHub Enterprise

If you want to run a Probot App against a GitHub Enterprise instance, you'll need to create and set the `GHE_HOST` environment variable inside of the `.env` file.

```env
GHE_HOST=fake.github-enterprise.com
```

> GitHub Apps are enabled in GitHub Enterprise 2.12 as an [early access technical preview](https://developer.github.com/enterprise/2.12/apps/) but are generally available in GitHub Enterprise 2.13 and above.