## 目次
1. [Gitコマンドの使い方](#gitコマンドの使い方)
    1. [作業コピーを最新の状態にしたい](#作業コピーを最新の状態にしたい)
    1. [リポジトリにファイルを追加したい](#リポジトリにファイルを追加したい)
    1. [ファイルを削除したい](#リポジトリにファイルを追加したい)
    1. [ファイル名を変更したい・ファイルを移動したい](#ファイル名を変更したいファイルを移動したい)
    1. [変更を元に戻したい](#変更を元に戻したい)
    1. [どこが変更されか確認したい](#どこが変更されか確認したい)
1. [ブランチ](#ブランチ)
    1. [ブランチの一覧を表示](#ブランチの一覧を表示)
    1. [ブランチを作成する](#ブランチを作成する)
    1. [ブランチを削除する](#ブランチを削除する)
    1. [ブランチを移動する](#ブランチを移動する)
    1. [マージする](#マージする)

##  Gitコマンドの使い方

### 作業コピーを最新の状態にしたい
```bash
git pull
```

### リポジトリにファイルを追加したい
```bash
git add (ファイル名)
git commit -am "更新内容"
git push
```
* ファイルが大量にある場合は `git add .` と打つとすべてのファイルを追加できる。
* commit前に追加を取りやめたい場合は、`git reset`と打つ
* 初回は `git push origin master` と打つ。

### ファイルを削除したい
```bash
git rm (ファイル名)
```
リポジトリに反映するときはcommit後に、pushしてください。

### ファイル名を変更したい・ファイルを移動したい
```bash
git mv (ファイル名befor) (ファイル名after)
```
リポジトリに反映するときはcommit後に、pushしてください。

### 変更を元に戻したい
#### 一部のファイル
```bash
git checkout (ファイル名)
```
#### 特定のcommitまですべて戻す
```bash
git ckeckout (ハッシュ値)
```

### どこが変更されか確認したい
リポジトリ内にあるファイルと、ローカルにあるファイルの差分（更新箇所）を表示
```bash
git diff (ファイル名)
```


## ブランチ
### ブランチの一覧を表示
```bash
$ git branch -a
* develop
  master
  remote/origin/HEAD -> origin/master
  remote/origin/develop
  remote/origin/master
```


### ブランチを作成する
```bash
git branch (ブランチ名)
```

### ブランチを削除する
```bash
# ローカルのブランチを削除
git branch -d (ブランチ名)

# リモート(GitHubなど)のブランチを削除
git branch origin :(ブランチ名)
```
* ローカルとリモートの両方を実施する必要がある（まだpushされていない状態で、リモートにブランチが作成されていない場合はローカルのみで良い）
* mergeしていない更新があるが、強制的に削除したい場合は、`git branch -D (ブランチ名)`とする。


### ブランチを移動する
```bash
git checkout (ブランチ名)
```
* commitしていない変更がある場合は移動することができない。commitするかcheckoutなどで変更を取り消してから実行する必要がある。

### マージする
```bash
# ブランチの一覧を確認（現在はdevelop）
$ git branch -a
* develop
  master
  remote/origin/HEAD -> origin/master
  remote/origin/develop
  remote/origin/master

# masterに移動
$ git checkout master

# masterにdevelopブランチをマージ
$ git merge develop
```
