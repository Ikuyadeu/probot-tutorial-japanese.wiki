# イントロダクション

この内容は[Probotの公式ドキュメント](https://probot.github.io/docs/)(Ⓒ Probot 2017)をもとに日本語に改変したものです．[ライセンス](https://github.com/probot/probot.github.io/blob/master/LICENSE)

## はじめに

**Probotは，TypeScriptで記述されたGitHubb Appsのフレームワークです．**
Probotを利用することで，通常GitHub Appsを構築する際に必要となる，Webhookの受信，や認証ハンドラの実行などの開発を省くことができます．また，Probotの開発，公開，共有は自由に行うことができ，現在も多くのアプリケーションが公開されています(<https://probot.github.io/apps/>)

>注意:
本ドキュメントはgitおよびGitHubや簡単なプログラミングの知識を前提としています．gitやGitHubについては[こちら](https://techacademy.jp/magazine/6235)を参照ください

## オリジナルドキュメントとの違い

公式ドキュメントではJavaScriptでの実装方法を説明していますが，本ドキュメントではTypeScriptを利用します．
理由として

* ここ３ヶ月でProbotがJavaScriptからTypeScriptに移行し，今後TypeScriptでの開発が主になりそう
* JavaScriptと比較してバグを実行前に見つけやすい

ためです

また，公式ドキュメントにはありませんが，設定ファイルについてなど，つまづきやすい細かな部分について追記している箇所があります．これらはProbotの使用変更によって利用できなくなる可能性があります．最新の情報を得たい場合は公式ドキュメントを参照してください．
