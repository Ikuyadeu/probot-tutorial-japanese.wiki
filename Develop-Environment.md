# 開発環境

## Node.JS

Probotの実行には，[Node.js](https://nodejs.org/)が必要です．
安定版のLTSをインストールしましょう．(2018/8/5時点では8.11.3の方)
ターミナルで`node -v`を実行し8.3.0以上であれば問題はありません．そうでない場合は再インストールしてください．

## プログラミングエディタ

本チュートリアルではテキストエディタ[VS Code](https://code.visualstudio.com/))を使って進めていきます．
VS Codeは必要なテキストエディタ，ファイルブラウザ，コマンドラインターミナルを組み込んでいます．こちらにVS Codeのショートカットキーを用意しています．

## Git

作成したボットを管理するために[Git](https://git-scm.com/)を利用しましょう．

## GitHub

もし，[GitHub](https://github.com/)のアカウントを持っていないならGitHubに登録しましょう．
GitHubを利用することで作成したボットを公開することができます．
GitHubの利用方法はこちらのリンクを参照ください: <https://techacademy.jp/magazine/6235>

## tslint

作成したコードをきれいな状態にするためにはtslintの利用を推奨しています．
tslintはTypeScriptのソースコードを読みやすいソースコードに修正するための警告を出してくれます．
インストール方法は

```sh
npm -g install tslint
```

です．本チュートリアルのサンプルコードはtslintに従った構成になっています．
