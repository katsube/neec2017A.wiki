## 目次
1. [QUICK START](#quick-start)
1. [VMの操作](#vmの操作)
1. [Box](#box)
1. [Vagrantfile](#vagrantfile)

## QUICK START
### 初回
```
md centos
cd centos
vagrant init centos/7
vagrant up
（各種作業）
vagrant suspend
```
md ... フォルダ(ディレクトリ)の作成  
cd ... カレントディレクトリを移動

### 2回目以降
```
cd centos
vagrant up
（各種作業）
vagrant suspend
```

## VMの操作
Vagrant用のフォルダに移動してからコマンドを実行する
<table>
<tr>
  <th>カテゴリ</th><th>コマンド</th><th>説明</th>
</tr>
<tr>
  <td>初期化</td><td><code>vagrant init (box名)</code></td><td>フォルダを Vagrant用に初期化</td>
</tr>
<tr>
  <td rowspan="2">起動</td><td><code>vagrant up</code></td><td>VMを起動する</td>
</tr>
<tr>
  <td><code>vagrant reload</code></td><td>VMを再起動する</td>
</tr>
<tr>
  <td>ログイン</td><td><code>vagrant ssh</code></td><td>VMにCUI(SSH)でログインする。ID/PWの入力不要</td>
</tr>
<tr>
  <td rowspan="2">状態確認</td><td><code>vagrant status</code></td><td>VMの起動状態を確認(カレントディレクトリのみ)</td>
</tr>
<tr>
  <td><code>vagrant global-status</code></td><td>すべてのVMの起動状態を確認する</td>
</tr>
<tr>
  <td rowspan="2">終了</td><td><code>vagrant halt</code></td><td>完全にOSを終了する</td>
</tr>
<tr>
  <td><code>vagrant suspend</code></td><td>現在の状態をHDDに保存。復帰は<code>vagrant up</code></td>
</tr>
<tr>
  <td>破棄</td><td><code>vagrant destroy</code></td><td>VMを削除。<code>vagrant up</code>で初期状態から再開可能</td>
</tr>
</table>

## Box
### Boxを探す
1. [公式サイト](https://atlas.hashicorp.com/boxes/search)から検索できる。
1. 目当てのBoxが見つかったら、`vagrant init (box名)` と入力すると自動的にBoxがダウンロードされる

### 現在のVMをBoxとしてエクスポートする
```
vagrant package
```
package.boxというファイルが生成される。現在の状態のVMを他の人に共有したい場合などに利用する。

### エクスポートされたBoxを自分の環境に登録する
```
vagrant box add FOOBAR package.box
vagrant init FOOBAR
```
FOOBARの部分は好きな文字列に変更する。  
package.boxの部分はURLでも良い。サーバにあがっているファイルを直接取り込むこともできる。


## Vagrantfile

※準備中