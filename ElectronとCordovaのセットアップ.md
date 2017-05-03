## 目次
1. 共通
    1. [node.js](#node.js)
    1. [npm](#npm)
    1. [Visual C++ Build Tools](#visual-c-build-tools)
    1. [Python](#python)
1. Electron
    1. ElectronのWindows環境構築
1. Cordova
    1. Androidのビルド環境
    1. CordovaのWindows環境構築

## 共通
### node.js
1. [公式サイト](https://nodejs.org/en/)からLTS版をダウンロードする。
    * LTSはLongTermSupportの略称
1. ダウンロードしたmsiファイルをダブルクリックし、画面の指示に従う（基本的にデフォルトのままで良い）
1. PowerShellから `node --version` と叩き、結果が返ってくれば成功
```
PS C:\Users\katsube> node --version
v6.10.3
```

### npm
1. node.jsのインストールが正常に終了していれば、npmも同時に入っている。
1. PowerShellから `npm --version` と叩き、確認する。
```
PS C:\Users\katsube> npm --version
3.10.10
```
### Visual C++ Build Tools
1. [公式サイト](http://landinghub.visualstudio.com/visual-cpp-build-tools)から「Download Visual C++ Build Tools 2015」をクリックしダウンロードする。
1. ダウンロードしたexeファイルをダブルクリックし、画面の指示に従う（基本的にデフォルトのままで良い）

### Python
1. [公式サイト](https://www.python.org/downloads/)から、2.7系をダウンロードする。
1. ダウンロードしたmsiファイルをダブルクリックし、画面の指示に従う（基本的にデフォルトのままで良い）
