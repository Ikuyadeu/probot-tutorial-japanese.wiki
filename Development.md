# アプリ開発

このページでは実際にProbotアプリケーションを作る方法を紹介します．

## 最初のアプリケーション

どんなProbotアプリケーションも最初の作成手順は基本的に同じです．`npm init probot-app --typescript`コマンドを実行して作成します．このコマンドを実行するだけで，指定のディレクトリにProbotアプリケーションのスケルトンを簡単に作成します．

```sh
cd # ホームディレクトリに移動
mkdir Probot # Probotディレクトリを作成
cd Probot    # Probotディレクトリに移動
```

```sh
npx create-probot-app --typescript my-first-app
```

実行後にでてくる下記の質問には自由に答えてください (あとで変更できます)．
面倒な場合はエンターキーを押し続けるだけでも大丈夫です．

```txt
Let's create a Probot app!
? App name: my-first-app
? Description of app: A Probot app
? Author's full name: YukiUeda
? Author's email address: ikuyadeu@yahoo.co.jp
? Homepage:
? GitHub user or org name: Ikuyadeu
? Repository name: my-first-app
created files...
Finished scaffolding files!

Installing Node dependencies!

Done! Enjoy building your Probot app!
```

>もしここで`npm ERR! cb() never called!`が出力された場合は

```sh
cd my-first-app
npm install
```

>を実行してみてください

できあがったソースコードは

```sh
cd my-first-app
code .
```

で確認することができます．

ここで重要なファイルは`src/index.ts`と`package.json`です．`src/index.ts`にはProbotアプリケーションのコードを記述します．`package.json`には利用する外部のパッケージやモジュールを記述します([詳しい記述サイト](https://qiita.com/dondoko-susumu/items/cf252bd6494412ed7847))．

## 手動でGitHub Appの設定

以下の手順で自動的にGitHub Appの設定を行います．

1. ローカルで`npm run build`, `npm run dev`を実行します．
1. 次にlocalhost:3000にアクセスします (またはカスタム Glitch URL).
1. 以下のようなページが見れます: <img width="625" alt="screen shot 2018-09-25 at 10 01 28 pm" src="https://user-images.githubusercontent.com/13410355/46052950-a19e2900-c10e-11e8-9e7e-0c803b8ca35c.png">
1. **Register a GitHub App** ボタンをクリックします.
1. 次にapp名を選びます.
1. GitHub App登録後，アプリケーションのインストールにリダイレクトされます． 同時に， ローカルの`.env`の確認しましょう．リダイレクトで登録された情報が送られているはずです．
1. テスト用リポジトリにインストールし，webhookを起動させましょう！
1. 完了です [デバッグ](# デバッグ) でさらにProbot Appについて，勉強し開発しましょう．

GitHub App Manifests--otherwise known as easy app creation--make it simple to generate all the settings necessary for a GitHub App. This process abstracts the [Configuring a GitHub App](#configuring-a-github-app) section. You can learn more about how GitHub App Manifests work and how to change your settings for one via the [GitHub Developer Docs](https://developer.github.com/apps/building-github-apps/creating-github-apps-from-a-manifest/).

## 手動でGitHub Appの設定

アプリケーションを実行するためには，ローカルマシンにwebhooksを配信するようにGitHub Appを設定する必要があります．

1. `.env.example`を`.env`という名前に変更して，あなたのローカルマシン上にコピーしてください．
1. [smee.io](https://smee.io) を開き，**"Start a new channel"**をクリックしてください． Webhook Proxy URLが生成されます．（例：`https://smee.io/XXXXXXXXXXXXXXX`）`.env`に記述されている`WEBHOOK_PROXY_URL`を直前にsmee.ioで生成したWebhook Proxy URLに設定（置換）してください．
1. [Register new GitHub App](https://github.com/settings/apps/new) にアクセスして以下の設定でGitHub Appを作成します．:
    - **GitHub App name**：任意のGitHub Appの名前を記述してください．
    - **Homepage URL**：`http://localhost:1410`
    - **User authorization callback URL**：`http://localhost:1410/auth.callback`
    - **Webhook URL**：前の手順にもある `WEBHOOK_PROXY_URL`を使用してください．
    - **Webhook Secret:** ：`development` と記述してください．（注：GitHubではオプションとなっていますが，最適なセキュリティ設定のために，Probotでは，これを設定してください．）．
    - **Permissions**：基本は全てを `Read & write` にすることを推奨します．アプリにアクセスさせたいデータを選択することができます．（注：Issuesのみを読み，書くようなアプリを作成する場合はIssuesのみを `Read & write` にします．）
    - **Subscribe to events**：基本は全てをチェックすることを推奨します．購読したいイベントを選択することができます．基本は上記**Permissions**と似たようなものと思ってもらって良いです．（例：Label の生成，編集，削除など）
    - **Where can this GitHub App be installed?**：公開時は `Any account` である必要がある．
1. 秘密鍵（private key）をダウンロードし，あなたのプロジェクトのルートディレクトリに移動させます．プロジェクトのルートにある限り，Probotはファイル名に関係なく自動的にファイルを探します．![private-key](images/private-key.png)
1. `.env`を編集し，作成したアプリのIDに`APP_ID`を設定します．

App IDは，アプリ設定ページで以下のように記述されています．
![app-settig](https://user-images.githubusercontent.com/5713670/42248717-f6bf4f10-7edb-11e8-8dd5-387181c771bc.png)

## リポジトリにアプリをインストール

テストリポジトリを作成し，アプリの設定ページで"Install"ボタンをクリックしてアプリをインストールします．（例：`https：// github.com / apps / your-app`）

## アプリをローカルで実行

これでローカルマシン上でアプリケーションを実行する準備が整いました． `$ npm run dev`を実行してサーバを起動します．

```sh
$ npm run build # アプリをコンパイル
$ npm run dev # アプリを実行

> my-app@1.0.0 dev /Users/z/Desktop/foo
> nodemon --exec "npm start"

[nodemon] 1.17.2
[nodemon] to restart at any time, enter `rs`
[nodemon] watching: *.*
[nodemon] starting `npm start`

> my-app@1.0.0 start /Users/z/Desktop/foo
> probot run ./index.js

Yay, the plugin was loaded!
18:11:55.838Z DEBUG Probot: Loaded plugin: ./index.js
```

`dev`スクリプトは[nodemon](https://github.com/remy/nodemon#nodemon)を使ってあなたのアプリケーションを起動します．これはあなたのローカル開発環境のファイルの変更を監視し，サーバを自動的に再起動します．
もし，`nodemon`が実行できない場合は

```sh
npm install -g nodemon
```

でインストールしてください．
また`npm run dev`に失敗した場合は
`npm run rebuild`を実行することで成功することがあります．

### その他の利用可能なスクリプト

- `$ npm start`はファイルを見ずにアプリを起動します．
- `$ npm run lint`を実行すると，[standard](https://www.npmjs.com/package/standard)を使ってコードをlintすることができます．

## デバッグ

1. 常に `$ npm install`を実行させておきます．そして，`package.json`を変更した場合はサーバを再起動してください．
1. 冗長なロギングを有効にするには，次のコマンドを実行してサーバを起動します． `$ LOG_LEVEL = trace npm start`

次の[[Webhooks]]ではGitHub Webhooksを使ったGitHubのイベントを取得します．
