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

### プラットフォームを追加/削除する
プロジェクト用のフォルダに移動し実行する。
```bash
# 追加
cordova platform add [android|ios|browser|windows|osx]

# 削除
cordova platform remove [android|ios|browser|windows|osx]

# 追加済みプラットフォームの一覧
cordova platform list
```
