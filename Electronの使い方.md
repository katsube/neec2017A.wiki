## 目次
1. [参考ページ](#参考ページ)
1. [チュートリアル](#チュートリアル)
    1. [初期ファイルの準備](#1初期ファイルの準備)
    1. [実行](#2実行)
    1. [配布用パッケージの作成](#3配布用パッケージの作成)
1. [APIを利用する](#APIを利用する)
    1. [メニュー](#メニュー)


## 参考ページ
* 公式サイト https://electron.atom.io/
  * [GitHub](https://github.com/electron/electron/)
  * ドキュメント ([公式](https://electron.atom.io/docs/) | [GitHub](https://github.com/electron/electron/tree/master/docs) )
    * [Quick Start](https://github.com/electron/electron/blob/master/docs/tutorial/quick-start.md)

## チュートリアル
[Quick Start](https://github.com/electron/electron/blob/master/docs/tutorial/quick-start.md)を参考にし、かんたんなアプリケーションを作成する。

### 1.初期ファイルの準備
適当な名前のフォルダ(ここでは`sampleapp`)を作成し、その中に次の3つのファイルを置く。
<pre>
sampleapp/
├── package.json
├── index.html
└── main.js
</pre>

package.json
```javascript
{
  "name"    : "sampleapp",
  "version" : "0.1.0",
  "main"    : "main.js"
}
```
index.html
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
  </head>
  <body>
    <h1>Hello World!</h1>
    We are using node <script>document.write(process.versions.node)</script>,
    Chrome <script>document.write(process.versions.chrome)</script>,
    and Electron <script>document.write(process.versions.electron)</script>.
  </body>
</html>
```

main.js
```javascript
const {app, BrowserWindow} = require('electron')
const path = require('path')
const url  = require('url')
let win

/**
 * ウィンドウ作成
 */
function createWindow () {
  // 新規にウィンドウを作成
  win = new BrowserWindow({width: 800, height: 600})  // 縦横のサイズを指定
  win.loadURL(url.format({
    pathname: path.join(__dirname, 'index.html'),     // index.htmlを開く
    protocol: 'file:',
    slashes: true
  }))

  // DevTools(デベロッパーツール)を開く
  // win.webContents.openDevTools()

  // ウィンドウが閉じられたら、インスタンスを破棄。
  win.on('closed', () => {
    win = null
  })
}

//---------------------------------------
// イベント
//---------------------------------------
// 準備が整ったら createWindow() を実行
app.on('ready', createWindow)

// ウィンドウがすべて閉じられたら
app.on('window-all-closed', () => {
  // アプリケーションを終了する
  if (process.platform !== 'darwin') {  //darwin == macOS をのぞく
    app.quit()
  }
})

// macOSでDockアイコンをクリックした場合など
app.on('activate', () => {
  // 再びウィンドウを作成する
  if (win === null) {
    createWindow()
  }
})
```

### 2.実行
先ほどの`sampleapp`フォルダに移動し、`electron`コマンドを叩き実行します。ウィンドウが新規に立ち上がり、アプリケーションのように実行することができます。
```bash
$ cd sampleapp
$ electron .
```

### 3.配布用パッケージの作成
[electron-packager](https://github.com/electron-userland/electron-packager)を使用し、Windows(exe)やmacOS(app)用の実行可能なファイルを作成します。
まずはelectronのバージョンを確認します。
```bash
$ electron --version
v1.6.11
```

`sampleapp`フォルダに移動し、次のコマンドを実行します。
```bash
$ cd sampleapp
$ electron-packager . sample --platform=win32 --arch=x64 --electron-version=1.6.11
```

--platformは作成する環境を指定します。

|OS|コマンドラインで指定する文字列|
|--|----------------------|
|Windows|win32|
|macOS|darwin, mas|
|Linux|linux|
|全部入り|all|

--archは以下のいずれかを指定。

|CPU|コマンドラインで指定する文字列|
|--|----------------------|
|32bit|ia32|
|64bit|x64|
|ARM|armv7l|

`sampleapp`フォルダに新しくplatform毎にフォルダが生成されていれば成功です。実際にダブルクリックして挙動を確認してみましょう。



## APIを利用する
### メニュー
main.jsを次のように書き換えます。

```javascript
const {app, BrowserWindow, Menu} = require('electron')     // Menu追加
const path = require('path')
const url  = require('url')

//-----------------------
// メニュー構造の定義
//-----------------------
const template = [
  {
    label: 'File',
    submenu: [
      {label: 'New File', click: ()=>{ console.log("New file fooooo") } },
      {type: 'separator'},
      {label: 'Save', accelerator: 'CmdOrCtrl+S', click: ()=>{ console.log("save") }},
      {label: 'Exit', accelerator: 'CmdOrCtrl+Q', click: ()=>{ console.log("quit"); app.quit() } }
    ]
  },
  {
    label: 'Help',
    submenu: [
      {label: 'About'}
    ]
  },
];

let win
function createWindow () {
  win = new BrowserWindow({width: 800, height: 600})
  win.loadURL(url.format({
    pathname: path.join(__dirname, 'index.html'),
    protocol: 'file:',
    slashes: true
  }))

  //-----------------------
  // メニューをアプリに追加
  //-----------------------
  let menu = Menu.buildFromTemplate(template)
  Menu.setApplicationMenu(menu)

  win.on('closed', () => {
    win = null
  })
}

app.on('ready', createWindow)
app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit()
  }
})
app.on('activate', () => {
  if (win === null) {
    createWindow()
  }
})
```