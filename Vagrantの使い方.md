## 目次
1. VMの操作
    1. [VMの起動](#VMの起動)
    1. [VMの終了](#VMの終了)
    1. [VMの破棄](#VMの破棄)
1. [Vagrantfile](#vagrantfile)

## VMの操作
### VMの起動
VMを作成したフォルダに移動し、以下のコマンドを打つだけです。初回起動時は時間がかかります。
```
vagrant up
```

### VMの終了
VMを作成したフォルダに移動し、目的にあったコマンドを打ちます。
|コマンド|説明|
|-----|----|
|vagrant halt|完全にOSを終了する|
|vagrant suspend|現在の状態をHDDに保存します。復帰するときは`vagrant up`|


### VMの破棄


## Vagrantfile
