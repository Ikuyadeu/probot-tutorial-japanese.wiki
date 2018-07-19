# イントロダクション

## オリジナルドキュメントとの違い

この内容は[Probotの公式ドキュメント](https://probot.github.io/docs/)をもとに日本語に改変したものです．
公式ドキュメントではJavaScriptでの実装方法を説明しています．
本ドキュメントではJavaScriptではなくTypeScriptを利用します．
理由として

* ここ３ヶ月でProbotがTypeScriptに移行しつつある
* JavaScriptと比較してバグを実行前に見つけやすい

ためです

## はじめに

**Probotは，TypeScriptで記述されたGitHubb Appsのフレームワークです．**
Probotを利用することで，通常GitHub Appsを構築する際に必要となる，Webhookの受信，や認証ハンドラの実行などの開発を省くことができます．

また，Probotの開発，公開，共有は簡単に行うことができます．
下記はProbotで開発されたアプリケーションです．
<https://probot.github.io/apps/>

次に