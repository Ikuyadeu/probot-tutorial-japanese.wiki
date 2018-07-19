# Deployment

すべてのアプリは，"stand-alone"でデプロイすることも，1つのデプロイで他のアプリと組み合わせることもできます．

> **注意喚起！** [apps in the @probot organization](https://github.com/search?q=topic%3Aprobot-app+org%3Aprobot&type=Repositories)のアプリケーションのほとんどには，オープンソースプロジェクトに使用できる公式のホストされたアプリケーションがあります． 独自のインスタンスをデプロイしたくない場合は，ホストされたインスタンスを使用します．

**Contents:**

1. [Create the GitHub App](#create-the-github-app)
1. [Deploy the app](#deploy-the-app)
    1. [Glitch](#glitch)
    1. [Heroku](#heroku)
    1. [Now](#now)
1. [Share the app](#share-the-app)
1. [Combining apps](#combining-apps)
1. [Error tracking](#error-tracking)

## Create the GitHub App

デプロイにはまずアプリ（[App](https://developer.github.com/apps/)）が必要．

1. [GitHub Appの作成](https://github.com/settings/apps/new) （参考：XXX）：
    - **Homepage URL**: あなたのアプリのGitHubリポジトリへのURL．   - **Webhook URL**:まずは`https://example.com/`を使用してください．後に，デプロイされたアプリのURLでこれを更新します．
    - **Webhook Secret**: デプロイされたアプリを設定するには少しの時間が必要となるため，`openssl rand -base64 32`で一意の秘密を生成して保存します．

2. アプリから秘密鍵をダウンロードしてください．

3. アプリページの左上にある**Install**ボタンをクリックしてください． これにより，リポジトリの全部または一部にアプリケーションをインストールするオプションが提供されます．

## Deploy the app

任意のクラウドプロバイダにアプリケーションをデプロイするには，3つの環境変数が必要です．：

- `APP_ID`: アプリのID．このIDは，[app settings page](https://github.com/settings/apps)で入手することができます．
- `WEBHOOK_SECRET`: あなたがアプリを作成したときに生成した**Webhook Secret**．

そして，以下のいずれか，：

- `PRIVATE_KEY`: アプリの作成後にダウンロードした秘密鍵の内容．もしくは...
- `PRIVATE_KEY_PATH`: 秘密鍵ファイルのパス．

（注：`PRIVATE_KEY`は`PRIVATE_KEY_PATH`よりも優先されます．）

### Glitch

Glitchを使用すると，nodeアプリケーションを無料でホストし，ブラウザで直接編集することができます． 実験や単純なアプリの公開では十分です．

1. [Glitch上で新しいアプリの作成](https://glitch.com/edit/#!/new-project)．
2. 右上にあるアプリケーション名をクリックし，詳細オプションを押してから「Import from GitHub」をクリックします．（このオプションを有効にするには，GitHubアカウントでログインする必要があります．）そして，インポートする完全なリポジトリ名を入力します．例えば [welcome app](https://github.com/behaviorbot/new-issue-welcome)の場合は，`behaviorbot/new-issue-welcome`となります．`new-issue-welcome`アプリは自分のアプリを使い始めるための素晴らしいテンプレートです！
3. Next open the `.env` file and replace its content with
4. 次に， `.env`ファイルを開き，その内容の，

   ```env
   APP_ID=<your app id>
   WEBHOOK_SECRET=<your app secret>
   PRIVATE_KEY_PATH=.data/private-key.pem
   NODE_ENV=production
   ```

   2つの`<...>`（your app id，your app secret）プレースホルダーをあなたのアプリの値に置換します．ちなみに，`.env`ファイルは，他の人がアクセス，見ることはできません．

5. `New File`ボタンを押して `.data/private-key.pem`と入力します． そこにGitHub Appの `private-key.pem`の内容を貼り付けて保存します． `.data`フォルダ内のファイルは，他の人が見ることもアクセスすることもできないため，秘密鍵は安全です．
6. これで，あなたのアプリはすでに起動しているはずです :thumbsup: ．上の `Show`ボタンを押してURLを`Webhook URL`の値として貼り付けます．貼り付けたばかりの`Webhook URL`の末尾から`/probot`を削除してください．

Enjoy!

**ボーナス:**
[glitch-deploy](https://github.com/gr2m/glitch-deploy)を使用して端末から直接，または[continuous deployment](https://github.com/gr2m/glitch-deploy#deploy-from-ci)としてアプリをデプロイできます．

### Heroku

ProbotはHeroku上で[any other Node app](https://devcenter.heroku.com/articles/deploying-nodejs)のように動作します． [creating the GitHub App](#create-the-github-app)の後，：

1. [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)クライアントがインストールされていることを確認してください．

2. デプロイするアプリをクローンします．（例：`git clone https://github.com/probot/stale`）

3. `heroku create`コマンドでHerokuアプリケーションを作成します：

        $ heroku create
        Creating arcane-lowlands-8408... done, stack is cedar
        http://arcane-lowlands-8408.herokuapp.com/ | git@heroku.com:arcane-lowlands-8408.git
        Git remote heroku added

4. [app settings page](https://github.com/settings/apps)に戻って**Webhook URL**をデプロイされたURLに更新してください．（例：`http://arcane-lowlands-8408.herokuapp.com/`）

5. Herokuアプリケーションの設定， `APP_ID`と `WEBHOOK_SECRET`を置換し， `PRIVATE_KEY`のパスを設定します．：

        $ heroku config:set APP_ID=aaa \
            WEBHOOK_SECRET=bbb \
            PRIVATE_KEY="$(cat ~/Downloads/*.private-key.pem)"

6. `git push`でherokuにアプリをデプロイする．：

        ```sh
        $ git push heroku master
        ...
        -----> Node.js app detected
        ...
        -----> Launching... done
              http://arcane-lowlands-8408.herokuapp.com deployed to Heroku
        ```

7. アプリが起動している必要があります！アプリがwebhookデータを受信していることを確認するには，アプリのログを次のようにすることができます：

   ```sh
   heroku config:set LOG_LEVEL=trace
   heroku logs --tail
   ```

### Now

Zeit [Now](http://zeit.co/now)は，Probotアプリケーションを実行するための素晴らしいサービスです． [creating the GitHub App](#create-the-github-app)をした後，：

1. `npm i -g now`でCLIをインストールしてください．

2. デプロイするアプリをクローンします．
3. （例：`git clone https://github.com/probot/stale`）

4. 以下ように `now-start`スクリプトに `package.json`に追加してください．：

        "now-start": "PRIVATE_KEY=$(echo $PRIVATE_KEY_BASE64 | base64 -d) npm start"

5. `APP_ID`と `WEBHOOK_SECRET`をそれらの変数の値に置き換え， `PRIVATE_KEY_BASE64`を設定するために`now`を実行してください．：

        $ now -e APP_ID=aaa \
            -e WEBHOOK_SECRET=bbb \
            -e NODE_ENV=production \
            -e PRIVATE_KEY_BASE64="$(cat ~/Downloads/*.private-key.pem | base64)"

    （注：詳細ログを取得するには `-e LOG_LEVEL = trace`，もしくは，`-e LOG_LEVEL=info`を追加してください．）

6. デプロイが開始されたら，[app settings page](https://github.com/settings/apps)に戻り，**Webhook URL**をデプロイメントのURLに更新します．（`now`はあなたのクリップボードにコピーされています．）

7. あなたのアプリが起動している必要があります！ 長期間使用するには，アプリのエイリアスを作成します． エイリアスを作成した後，ダウンタイムなしで新しいデプロイURLに置換できます．

        ```sh
        $ now alias set https://your-generated-url.now.sh https://a-fancier-url.now.sh
        ```

8. webhooksに即座に対応するように，あなたのアプリを永久に稼動させておくこともできます．
        ```sh
        $ now scale https://a-fancier-url.now.sh 1
        ```

## Share the app

Probotのウェブサイトには，[featured apps](https://probot.github.io/apps)のリストが公開されています． あなたのアプリを他者が発見して使用できるように，[adding your app to the website](https://github.com/probot/probot.github.io/blob/master/CONTRIBUTING.md#adding-your-app
)に追加することを検討してください．

## Combining apps

1つのインスタンスに複数のアプリケーションをデプロイするには，既存のアプリケーションが依存関係としてリストされている新しいアプリケーションを作成します．

`package.json`:

```json
{
  "name": "my-probot-app",
  "private": true,
  "dependencies": {
    "probot-autoresponder": "probot/autoresponder",
    "probot-settings": "probot/settings"
  },
  "scripts": {
    "start": "probot run"
 },
 "probot": {
   "apps": [
     "probot-autoresponder",
     "probot-settings"
   ]
 }
}
```

## Error tracking

Probotには，[Sentry](https://github.com/getsentry/sentry)，例外追跡プラットフォーム（exception tracking platform）のクライアントがバンドルされています．
Sentryを有効にするには，：

  1. [MarketplaceからSentryをインストール](https://github.com/marketplace/sentry)してください．（[10k events/month free](https://github.com/marketplace/sentry/plan/MDIyOk1hcmtldHBsYWNlTGlzdGluZ1BsYW40Nw==#pricing-and-setup)）または，[host your own instance](https://github.com/getsentry/sentry)）（学生は[extra Sentry credit](https://education.github.com/pack)ができます．）
  1. DSNを見つけるには，設定手順に従ってください．
  1. 取得したDSNで `SENTRY_DSN`環境変数を設定してください．
