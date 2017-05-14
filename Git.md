## 目次
1. [設定ファイルの準備](#設定ファイルの準備)
1. [リポジトリの作成](#リポジトリの作成)
1. [他の人が作成したリポジトリを自分のPCにcloneしたい時](#他の人が作成したリポジトリを自分のpcにcloneしたい時)
1. [Gitコマンドの使い方](#gitコマンドの使い方)
    1. 作業コピーを最新の状態にしたい
    1. リポジトリにファイルを追加したい
    1. ファイルを削除したい
    1. ファイル名を変更したい・ファイルを移動したい
    1. 変更を元に戻したい
    1. どこが変更されか確認したい

## 設定ファイルの準備
以下の内容を `C:\Users\[ユーザー名]` の直下に `.gitconfig` というファイル名で保存します。
name, emailの箇所は自分の物に変更してください。
```ini
[user]
	name = Makito Katsube
	email = katsubemakito@gmail.com
[https]
	proxy = http://cache9.hac.neec.ac.jp:8080
[http]
	proxy = http://cache9.hac.neec.ac.jp:8080
[push]
	default = simple
[credential]
	helper = cache --timeout=28800
[color]
	ui = auto
```

テザリングや自宅など、実習室以外のネットワーク環境で使用するときは、`proxy=〜`の行をコメントアウトしてください。
コメントアウトは、行頭に`#`か`;`をつけます。
```ini
# [https]
#	proxy = http://cache9.hac.neec.ac.jp:8080
# [http]
#	proxy = http://cache9.hac.neec.ac.jp:8080
```

## リポジトリの作成
[GitHub](https://github.com/)にログインし、リポジトリを作成します（昨年やった通り）。すると次のような画面が表示されるので、これにそってコマンドを叩いていきます。  
　※初回はGitHubにログインするためのID/PWの入力を求められます。

![GitHub](/katsube/neec2017A/wiki/image/github_newrepos.png)


## 他の人が作成したリポジトリを自分のPCにcloneしたい時

### STEP1. リポジトリにユーザーを追加
1. リポジトリの作成者に自分をCollaboratorsに追加してもらいたいとお願いします。（GitHubのユーザー名を伝えます）
1. リポジトリの作成者は次の作業を行います。
    1. リポジトリの`Settings`タブ→`Collaborators`とたどります。（ログイン時のパスワードの入力を求められます）
    1. テキストボックスに追加したいユーザー名を入力し`add collaborator`ボタンをクリック

### STEP2. GitHubからURLを取得
1. GitHubのリポジトリのページに行き、緑色の「clone or download」ボタンをクリック
1. 「Clone with SSH」となっている場合は、右横にある「Use HTTPS」リンクをクリック （実習室の制約の関係です）
1. URLをクリップボードにコピー

### STEP3. クローン
1. PowerShellを起動し適当な場所で `git clone (リポジトリのURL)` とコマンドを叩きます
1. リポジトリと同じ名前のフォルダが作成され、中にはファイルが入っています（リポジトリにファイルが存在する場合）

##  Gitコマンドの使い方

### 作業コピーを最新の状態にしたい
```
git pull
```

### リポジトリにファイルを追加したい
```
git add (ファイル名)
git commit -am "更新内容"
git push
```
* ファイルが大量にある場合は `git add .` と打つとすべてのファイルを追加できる。
* commit前に追加を取りやめたい場合は、`git reset`と打つ
* 初回は `git push origin master` と打つ。

### ファイルを削除したい
```
git rm (ファイル名)
```
リポジトリに反映するときはcommit後に、pushしてください。

### ファイル名を変更したい・ファイルを移動したい
```
git mv (ファイル名befor) (ファイル名after)
```
リポジトリに反映するときはcommit後に、pushしてください。

### 変更を元に戻したい
#### 一部のファイル
```
git checkout (ファイル名)
```
#### 特定のcommitまですべて戻す
```
git ckeckout (ハッシュ値)
```

### どこが変更されか確認したい
リポジトリ内にあるファイルと、ローカルにあるファイルの差分（更新箇所）を表示
```
git diff (ファイル名)
```
