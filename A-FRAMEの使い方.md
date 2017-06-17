## 目次
1. [参考ページ](#参考ページ)
1. [インストール](#インストール)
1. [クイックスタート](#クイックスタート)
    1. [PCブラウザで動作確認](#PCブラウザで動作確認)
    1. [スマホアプリで動作確認](#スマホアプリで動作確認)
1. [基礎知識](#基礎知識)
    1. [回転させる](#回転させる)
    1. [テクスチャ](#テクスチャ)
    1. [背景画像](#背景画像)

## 参考ページ
* 公式サイト https://aframe.io/
  * ドキュメント　https://aframe.io/docs/0.5.0/introduction/

## インストール
公式サイトから[JavaScriptのファイル](https://aframe.io/releases/0.5.0/aframe.min.js)をダウンロードすればOK。  
https://aframe.io/docs/0.5.0/introduction/installation.html#include-the-js-build
  * 「Include the JS Build」の段落にある「Production version」をクリック

## クイックスタート
### PCブラウザで動作確認
以下のようにファイルを設置し、ブラウザでindex.htmlを開いてみてください。
<pre>
sampleaframe/
├── index.html
└── aframe.min.js
</pre>

index.html
```html
<!DOCTYPE html>
<html>
  <head>
    <script src="aframe.min.js"></script>
  </head>
  <body>
    <a-scene>
      <a-box position="-1 0.5 -3" rotation="0 45 0" color="#4CC3D9"></a-box>
      <a-sphere position="0 1.25 -5" radius="1.25" color="#EF2D5E"></a-sphere>
      <a-cylinder position="1 0.75 -3" radius="0.5" height="1.5" color="#FFC65D"></a-cylinder>
      <a-plane position="0 0 -4" rotation="-90 0 0" width="4" height="4" color="#7BC8A4"></a-plane>
      <a-sky color="#ECECEC"></a-sky>
    </a-scene>
  </body>
</html>
```
通常、PCのWebブラウザでそのまま表示しただけだとVRモードにならず、WebGLで３Dモデルが描画されます。


### スマホアプリで動作確認
[[Cordovaの使い方]]を参考にし、Androidアプリ化し実行してみます。

```bash
$ cordova create aframe
$ cd aframe
$ cordova platform add android
```

次のようにwwwフォルダの下に先ほどのファイルを配置します。wwwフォルダ内に最初から存在していたファイルはそのままでかまいません(最初にあったindex.htmlはリネームするなどしてどこかに取っておいても良いでしょう)
<pre>
aframe/
├── config.xml
├── hooks/
├── platforms/
├── plugins/
└── www/
     ├── index.html    ★追加
     └── aframe.min.js ★追加
</pre>

ここまで準備できたら実機で実行してみます。
```bash
$ cordova run android
```
スマホを横にしてみましょう。以下のような画面が表示されたでしょうか？ スマホの設定で縦画面に固定(ロック)している場合は解除する必要があります。
<img src="/katsube/neec2017A/wiki/image/aframe_android1.png">


#### cordova run時にエラーが出たら
もしも以下のようなエラーが出た場合、config.xmlを編集すると解決する場合があります。
```bash
Error: adb: Command failed with exit code 1 Error output:
Failed to install /Users/katsube/Desktop/aframe/platforms/android/build/outputs/apk/android-debug.apk:
Failure [INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package io.cordova.hellocordova signatures do not match
the previously installed version; ignoring!]
```

`config.xml`をテキストエディタなどで開き、冒頭2行目にある`<widget id="io.cordova.hellocordova"`の部分を他のアプリと重複しないと思われる文字列に変更してみてください。ここでは`net.katsubemakito.aframeexample`にしています。
```xml
<?xml version='1.0' encoding='utf-8'?>
<widget id="net.katsubemakito.aframeexample" version="1.0.0" xmlns="http://www.w3.org/ns/widgets" xmlns:cdv="http://cordova.apache.org/ns/1.0">
    <name>HelloCordova</name>
```


### 基礎知識
#### 回転させる
rotation属性を使用します。
```html
<a-cylinder position="1 0.75 -3" rotation="0 45 45" radius="0.5" height="1.5" color="#FFC65D"></a-cylinder>
```

#### テクスチャ
src属性を使用します。
```html
<a-cylinder src="https://i.imgur.com/mYmmbrp.jpg" position="1 0.75 -3" radius="0.5" height="1.5"></a-cylinder>
```

ただし、通常はAssetManagementSystemを利用するとパフォーマンスが向上します。AssetManagementSystemはレンダリング前にすべてのアセットを取得するとともに、ブラウザのキャッシュ機能が有効に作用します。
```html
<a-scene>
  <a-assets>
    <img id="boxTexture" src="https://i.imgur.com/mYmmbrp.jpg">
  </a-assets>

  <a-box src="#boxTexture" position="0 2 -5" rotation="0 45 45" scale="2 2 2"></a-box>
</a-scene>
```

#### 背景画像
a-skyタグにｓｒｃ属性で背景を設定することが可能です。ここでもAssetManagementSystemを利用しています。
```html
<a-scene>
  <a-assets>
    <img id="boxTexture" src="https://i.imgur.com/mYmmbrp.jpg">
    <img id="skyTexture"
      src="https://cdn.aframe.io/360-image-gallery-boilerplate/img/sechelt.jpg">
  </a-assets>

  <a-box src="#boxTexture" position="0 2 -5" rotation="0 45 45" scale="2 2 2"></a-box>
  <a-sky src="#skyTexture"></a-sky>
</a-scene>
```