## 目次
1. [参考ページ](#参考ページ)
1. [コマンド](#コマンド)
    1. [新しいプロジェクトを作成](#新しいプロジェクトを作成)
    1. [プラットフォーム](#プラットフォーム)
    1. [プラグイン](#プラグイン)
    1. [ビルド](#ビルド)
    1. [実行](#実行)
    1. [デバッグ](#デバッグ)
1. [環境設定](#環境設定)
    1. [.gitignore](#gitignore)
1. [ネイティブ機能](#ネイティブ機能)
    1. [バイブレーション](#バイブレーション)
    1. [カメラ](#カメラ)
1. [トラブルシューティング](#トラブルシューティング)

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

### プラットフォーム
プロジェクトフォルダに移動し実行する。
```bash
# 追加
cordova platform add [android|ios|browser|windows|osx]

# 削除
cordova platform remove [android|ios|browser|windows|osx]

# 追加済みプラットフォームの一覧
cordova platform list
```

### プラグイン
プロジェクトフォルダに移動し実行する。
```bash
# 検索 (最近はブラウザが起動して一覧画面が開く)
cordova plugins search [キーワード]

# 追加
cordova plugins add [プラグイン名]

# 追加したプラグインをconfig.xmlに記録 (動作確認して成功したら保存する)
cordova plugins save

# 追加済みプラグインの一覧
cordova plugins list [プラグイン名]

# 削除
cordova plugins remove [プラグイン名]

```

`plugins`ではなく`plugin`でも同じ意味になる。  
同様に `list`→`ls`、`remove`→`rm`。


### ビルド
プロジェクトフォルダに移動し実行する。  
ビルドは実行時に必要なファイルを作成するだけで、実行はされない。何らかの問題がある場合途中でエラーを表示し停止する。
```bash
# 全てのプラットフォームをビルド
cordova build

# 特定のプラットフォームをビルド
cordova build [android|ios|browser|windows|osx]
```
厳密には`cordova build` === `cordova prepare && cordova compile`ということ。


### 実行
プロジェクトフォルダに移動し実行する。  
ビルド処理を行った後に、実際に生成されたファイルを実行する。ビルド時にエラーが発生した場合は実行されない。例えばスマートフォンなどの実機が端末に接続されている場合は、スマートフォン上で実際に動作する。
```bash
# 全てのプラットフォームを実行
cordova run

# 特定のプラットフォームを実行
cordova run [android|ios|browser|windows|osx]
```

### デバッグ
プロジェクトフォルダに移動し実行する。  
エミュレーターがインストールされている場合、以下のコマンドでエミュレータ上で実行することができる。
```bash
# エミュレーターで実行
cordova emulate [android|ios|browser|windows|osx]

# 上記は以下のコマンドのエイリアス
cordova run --emulator [android|ios|browser|windows|osx]
```

また簡易的なサーバとブラウザを起動し動作チェックすることができる。毎回実機やエミュレーターで確認するのは面倒なので、開発中は`serv`で確認し、ある程度出来たら`emulate`や`run`で確認するのが良い。
```bash
# 簡易的なサーバとブラウザを起動し動作チェック
cordova serve

# ポート番号を指定することも可能
cordova serve [ポート番号]
```



## 環境設定
### .gitignore
buildすれば生成される物、後からコマンドを叩けば復元可能な物はGit上で管理しない方が、リポジトリが肥大化せずに済む。必要に応じて以下の設定を行うことをおすすめする。
```ini
# Mac
.DS_Store

# Node
npm-debug.log
/node_modules

# Cordova
/platforms
/plugins

# res
resources/signing

### See
### https://github.com/phonegap/phonegap-app-developer/blob/master/.gitignore
```
上記設定だとpluginなどはGitで管理されないが、追加した物はconfig.xmlに記録されている。  
他の環境でも動作させたい場合は、`git clone`後に `cordova prepare`コマンドを叩くとconfig.xmlを参照し必要なプラグインを自動的にインストールし直してくれる。


## ネイティブ機能
### バイブレーション
スマホなどを震わせることができるバイブ機能を実装してみる([公式ドキュメント](https://cordova.apache.org/docs/en/latest/reference/cordova-plugin-vibration/index.html))
```bash
# バイブ用のプラグインを入れる
cordova plugin add cordova-plugin-vibration
```

```javascript
//3秒間バイブさせる
navigator.vibrate(3000);

//リズムを刻む (Android, WindowsPhoneのみ)
navigator.vibrate([1000, 1000, 3000, 1000, 5000]);  //1秒鳴らす、1秒待つ、3秒鳴らす、1秒待つ、5秒鳴らす
```

### カメラ
スマホのカメラの操作を行う([公式ドキュメント](https://cordova.apache.org/docs/en/latest/reference/cordova-plugin-camera/index.html))
```bash
# プラグインを入れる
cordova plugin add cordova-plugin-camera
```

```html
<!-- index.htmlに追加 -->
<form><button id="takepicture">写真</button></form>
<div>
  <img src="" id="myImage" width="500px" >
</div>
```

```javascript
// index.jsに追加
var app = {
  // 中略
  onDeviceReady: function(id) {
    this.receivedEvent('deviceready');

    var button = document.getElementById("takepicture");
    button.addEventListener("click", takePicture);
  }
}
app.initialize();

function takePicture(){
    navigator.camera.getPicture(onSuccess, onFail, {quality:25, destinationType:Camera.DestinationType.DATA_URL});
}
function onSuccess(imageData){
    var image = document.getElementById('myImage');
    image.src = "data:image/jpeg;base64," + imageData;
}
function onFail(message){
    alert('Failed because: ' + message);
}
```


## トラブルシューティング
### You have not accepted the license agreements of the following SDK components〜

どうもライセンス情報が保存されないバグらしい。  
以下のコマンドを叩くと回避できる場合がある。
```bash
# Android SDK Tools 25.2.3 and lower. Install the latest `platform-tools` for android-25
android update sdk --no-ui --all --filter platform-tools,android-25,extra-android-m2repository

# Android SDK Tools 25.2.3 and higher
sdkmanager --update
```

see https://stackoverflow.com/questions/39760172/you-have-not-accepted-the-license-agreements-of-the-following-sdk-components
