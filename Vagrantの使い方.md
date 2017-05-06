## 目次
1. [VMの操作](#vmの操作)

## VMの操作
<table>
<tr>
  <th>カテゴリ</th><th>コマンド</th><th>説明</th>
</tr>
<tr>
  <td>起動</td><td>vagrant up</td><td>VMを起動する</td>
</tr>
<tr>
  <td>ログイン</td><td>vagrant ssh</td><td>VMにCUI(SSH)でログインする。ID/PWの入力不要</td>
</tr>
<tr>
  <td rowspan="2">状態確認</td><td>vagrant status</td><td>VMの起動状態を確認する(カレントディレクトリのみ)</td>
</tr>
<tr>
  <td>vagrant global-status</td><td>すべてのVMの起動状態を確認する</td>
</tr>
<tr>
  <td rowspan="2">終了</td><td>vagrant halt</td><td>完全にOSを終了する</td>
</tr>
<tr>
  <td>vagrant suspend</td><td>現在の状態をHDDに保存。復帰するときは`vagrant up`</td>
</tr>
<tr>
  <td>破棄</td><td>vagrant destroy</td><td>VMを削除する。`vagrant up`で初期状態から再開できる</td>
</tr>
</table>
