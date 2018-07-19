# アプリ開発

## 準備

### Node.js

まずは，[Node.js](https://nodejs.org/)が必要です．
安定版のLTSをインストールしましょう．(執筆時点では8.11.3の方)
ターミナルで`node -v`を実行し8.3.0以上であれば問題はありません．そうでない場合は再インストールしてください．

## 最初のアプリケーション

最初に作るアプリケーションは「Hello World」を表示するプログラムにしましょう．具体的にはコメントで「Hello, World!」という文字列を表示するだけの単純なアプリケーションを，開発環境と本番環境でそれぞれ作成します．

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

```md
もしここで`npm ERR! cb() never called!`が出力された場合は

cd my-first-app
npm install

を実行してみてください
```

ここで重要なファイルは`src/index.ts`と`package.json`です．`src/index.ts`にはProbotアプリケーションのコードを記述します．`package.json`には利用する外部のパッケージやモジュールを記述します([詳しい記述サイト](https://qiita.com/dondoko-susumu/items/cf252bd6494412ed7847))．