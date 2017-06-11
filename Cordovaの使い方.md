## 参考ページ
* 公式サイト https://cordova.apache.org/
    * ドキュメント https://cordova.apache.org/docs/en/latest/

## コマンド
### 新しいプロジェクトを作成する
```
cordova create [プロジェクト名] 
```
プロジェクト名は半角英数字で。  
これ以降の操作は、新しくプロジェクト名のフォルダ(ディレクトリ)が作成されるので、その下に移動して行う。

### プラットフォームを管理する
プロジェクト用のフォルダに移動し実行する。
```bash
# 追加
cordova platform add [android|ios|browser|windows|osx]

# 削除
cordova platform remove [android|ios|browser|windows|osx]

# 追加済みプラットフォームの一覧
cordova platform list
```

### プラグインを管理する
プロジェクト用のフォルダに移動し実行する。
```bash
# 検索 (最近はブラウザが起動して一覧画面が開く)
cordova plugins search [キーワード]

# 追加
cordova plugins add [プラグイン名]

# 追加済みプラグインの一覧
cordova plugins list [プラグイン名]

# 削除
cordova plugins remove [プラグイン名]

```

`plugins`ではなく`plugin`でも同じ意味になる。  
同様に `list`→`ls`、`remove`→`rm`。

