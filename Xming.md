## 概要
クロスプラットフォーム環境を提供するxwindowシステムを用いたアプリケーション。
GUIでの操作を可能とする

## 動機
Tera Term上でVirtualBox上にSSH接続をしていたが、CUI操作しかできず、GUI操作をやりたくなった。

## 構築環境
CentOS8 on VirtualBox on Windows10

## 設定
XLaunch > Start a Program > Run Localにする

VirtualBox CentOSを再起動させる
> gedit &

と入力するとGUI画面が起動する

## 結末

VScodeは起動できなかｔった。なぜ？
vscodeのremote develop機能を用いたほうがよさそう