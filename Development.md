# アプリ開発

ここでは実際にProbotアプリを１から作ります．

## 準備

### Node.js

まずは，[Node.js](https://nodejs.org/)が必要です．
安定版のLTSをインストールしましょう．(執筆時点では8.11.3の方)
ターミナルで`node -v`を実行し8.3.0以上であれば問題はありません．そうでない場合は再インストールしてください．

## 最初のアプリケーション

どんなProbotアプリケーションも最初の作成手順は基本的に同じです．`npm init probot-app --typescript`コマンドを実行して作成します．このコマンドを実行するだけで，指定のディレクトリにProbotアプリケーションのスケルトンを簡単に作成します．

```sh
cd # ホームディレクトリに移動
mkdir Probot # Probotディレクトリを作成
cd Probot    # Probotディレクトリに移動
```

```sh
npm init probot-app --typescript my-first-app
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
created file: ~/Probot/my-first-app/.env.example
created file: ~/Probot/my-first-app/.gitignore
created file: ~/Probot/my-first-app/.travis.yml
created file: ~/Probot/my-first-app/CODE_OF_CONDUCT.md
created file: ~/Probot/my-first-app/CONTRIBUTING.md
created file: ~/Probot/my-first-app/LICENSE
created file: ~/Probot/my-first-app/README.md
created file: ~/Probot/my-first-app/package.json
created file: ~/Probot/my-first-app/tsconfig.json
created file: ~/Probot/my-first-app/.github/CODEOWNERS
created file: ~/Probot/my-first-app/test/index.test.js
created file: ~/Probot/my-first-app/src/index.ts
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

ここで重要なファイルは`src/index.ts`と`package.json`です．`src/index.ts`にはProbotアプリケーションのコードを記述します．`package.json`には利用する外部のパッケージやモジュールを記述します([詳しい記述サイト](https://qiita.com/dondoko-susumu/items/cf252bd6494412ed7847))．

## GitHub Appの設定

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

これでローカルマシン上でアプリケーションを実行する準備が整いました． `$ npm run dev`を実行してサーバを起動します：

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

でインストールしてください

### その他の利用可能なスクリプト

- `$ npm start`はファイルを見ずにアプリを起動します．
- `$ npm run lint`を実行すると，[standard](https://www.npmjs.com/package/standard)を使ってコードをlintすることができます．

## デバッグ

1. 常に `$ npm install`を実行させておきます．そして，`package.json`を変更した場合はサーバを再起動してください．
1. 冗長なロギングを有効にするには，次のコマンドを実行してサーバを起動します． `$ LOG_LEVEL = trace npm start`

次の[[Webhooks]]ではGitHub Webhooksを使ったGitHubのイベントを取得します．
