## 基本操作

### カーソルを抜けたい(Windows側に切り替えたい)
右側Ctrlボタンを押す

## 設定
### 表示画面が小さい
設定>ディスプレイ>表示倍率を変更すれば大きくすることができる

## マウスをシームレスにする
Guiest Additionsをインストールする
マウスのずれが無くなりパフォーマンスが向上するのでほぼ必須の機能
以下のパッケージをインストールする
```
sudo yum groupinstall "Development Tools"
Sudo yum install kernel-devel kernel-headers
```
Virtual boxメニューのデバイスからGuest additionsの挿入を選択する

## windowサイズを可変にする
設定の表示>スケールモードを選択
右Ctrl + Cで解除することができる

## CPUの負荷率を下げる
Virtual boxの設定で、CPUの数が2になっていると負荷が増えていた。
1に減らすことで劇的に改善した。理由は不明。