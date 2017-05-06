## 目次
1. [VMの操作](#vmの操作)

## VMの操作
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
