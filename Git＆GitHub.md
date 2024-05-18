# Git&GitHubの使い方

GitやGitHubの概念から、実際の使い方までを解説します。

## Github Gitとは何か

大雑把に言うと、Gitはバージョン管理システム、GitHubはコード共有を行うサービスです。実際の仕組みについては以下のURL記事を要参照です。これ以降の説明は、**基本概念を理解していることを前提**として進んでいきます。

[【初心者向け】Gitとは何なのか。基本用語やその仕組みをまとめています。](https://tcd-theme.com/2019/12/what-is-git.html?gclid=CjwKCAjw2OiaBhBSEiwAh2ZSP3-Y5SFGOXhk6btMOWm2A64TKsL3Zkhc03IFZI35CziB9E27oCcaPhoC024QAvD_BwE)

[Github公式サイト](https://github.co.jp/)

## Git-flow GitHub-flowを理解する

アプリケーション開発を行う中で、Gitを用いた開発手法はいくつか存在します。Git-flowやGitHub-flowはその代表となるものですので覚えておきましょう。どちらを用いるかに正解はなく、アプリケーション開発の規模に応じて使い分けることが必要です。

[【Git】ブランチ運用ルール「Git-flow」と「GitHub Flow」](https://supersoftware.jp/tech/20221021/17928/)

## ※Git初期設定が行っていない場合

Gitの初期設定が終わっていない場合、正常にpushコマンドが使えない可能性があります。
そのため、GitHubにアカウント登録した際に入力したユーザー名とEmailをGitのconfigファイルに登録する必要があります。

```shell
git config --global user.name "${github-userName}"
```

```shell
git config --global user.email "${github-email}"
```

## GitHub上にあるリモートリポジトリをクローンする

まずGitHub上にあるプロジェクトを取り込む場合、**git clone**コマンドを使います。
Httpsを用いてクローンをする場合は、GitHubリポジトリの[code]から[https]の下記に指定されているURLをコピーして、ローカルで以下のコマンドを実行してください。

```shell
git clone "${git-hub-repo-url}"
```

## クローンしたリポジトリに移動

クローン後、ローカルリポジトリに移動します。linuxのcdコマンドで該当するディレクトリに遷移してください。

```shell
cd "${local-repo-name}"
```

<!-- ## ローカルブランチにリモートブランチの変更分を取り込む

開発が進んでいく中で、リモートブランチの変更分をローカルブランチに取り込みたい場合があります。その際は**git pull**コマンドを用います。

```shell
git pull origin ${remote-bransh}
``` -->

## 開発の流れ

今回はGit-flowを用いた開発手法での実装を行っていきます。

### 前提条件

- リモートブランチとしてmain, developブランチが存在している
- リモートのdevelopブランチが、リモートのmainブランチよりも作業が進んでいる。(コミットが進んでいる)
  
## developブランチを作成&チェックアウトする

クローン後、mainブランチにいると思うので、developブランチにチェックアウトしましょう。このdevelopブランチは下記のコマンドで作成し、developブランチに移動します。

```shell
git switch -c develop
```

作業ブランチについては、どのような開発を行っているのかというのが**ー目でわかるようなブランチ名**にしてください。

## リモートリポジトリのdevelopブランチの変更分を取り込む

リモートリポジトリのコミットが、mainブランチよりも進んでいる場合、**git pull**コマンドを用いて変更分を取り込みます。

```shell
git pull origin develop
```

## 作業ブランチを作成し、チェックアウトする

**workTree** → add → commit

ここまで来たら、作業ブランチを作成しましょう。与えられたタスクに関連して、**feature/${any-branch-name}**という名前のブランチを作成しましょう。ブランチ名は作業目的が誰でもわかるような名前にしましょう。

```shel
git switch -c ${any-branch-name}
```

ここまで来たら、開発を開始できます。

## ファイル情報をステージングする

workTree → **add** → commit

一通り開発を行ったら、コミット対象となる変更分をステージングします。

### 全ファイルステージング

```shell
git add .
```

### 対象ファイルをステージング

```shell
git add ${file-path}
```

## ファイルをコミットする

workTree → add → **commit**  

コミットを行うことで、そこまでのファイルの変更点をスナップショットで保存することができます。

### コミットメッセージを指定してコミットを行う場合

```shell
git commit -m "${commit-message}"
```

### 任意のエディタでコミットメッセージを指定する場合

リモートブランチの変更分を取り込む場合や、コンフリクトを起こした場合は、以下のコマンドがおすすめです。

```shell
git commit
```

コミットメッセージはブランチ名の前にprefixをつけるのをおすすめします。

[【Git】コミットメッセージの先頭につけた方が良い単語リスト- prefix集 -](https://qiita.com/muranakar/items/20a7927ffa63a5ca226a)

## リモートリポジトリに作業ブランチをアップロードする

リモートリポジトリ(GitHub)に作業ブランチをpushする場合は以下の通りです。

```shell
git push origin ${any-branch-name}
```

アップロード済みの既存リポジトリにpushする場合でも同様のコマンドを実行してください。

## developブランチに戻る

ブランチをdevelopに切り替える方法は以下のとおりです。

```shell
git switch develop
```

※現在作業しているブランチ上でcommitが完了していない場合、エラーを吐きます。**git stash**コマンドなど実行し、変更を退避してからcheckoutを行ってください。

## ブランチの削除

ブランチの削除は対象ブランチから離れて実行してください。

```shell
git branch -D branch名
```

でできますが、実行できない場合は引数を*-D*に変更してください。
-Dは強制実行コマンドになります。
