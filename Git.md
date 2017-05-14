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

テザリングや自宅で使用する場合など、実習室以外の環境で使用するときは、`proxy=〜`の行をコメントアウトしてください。
コメントアウトは、行頭に `#` か `;`　をつけます。
```ini
# [https]
#	proxy = http://cache9.hac.neec.ac.jp:8080
# [http]
#	proxy = http://cache9.hac.neec.ac.jp:8080
```

## 一番最初にのみ実施すること
[GitHub](https://github.com/)にログインし、リポジトリを作成します（昨年やった通り）。すると次のような画面が表示されるので、これにそってコマンドを叩いていきます。  
　※初回はGitHubにログインするためのID/PWの入力を求められます。

![GitHub](/katsube/neec2017A/wiki/image/github_newrepos.png)