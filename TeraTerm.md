## 概要
telnetやSSHを通じてサーバーに接続するためのターミナルエミュレータ。

## 動機
VirtualBoxの使い勝手が悪すぎてWindows上から気軽にVirtualBox上のCentosを操作したくなった。

- CentOSからWindowsに跨いだコピペができない
- マウス操作をいちいち切り替えなければいけない
- 画面が小さすぎる　自由に調整できない

## 結果
- WindowとCentOSの操作の切り替えが非常に楽になった
- CUIでの操作はこれがベスト環境だと思った
- GUIでの操作はできない(Xmingを使えばできるが、、、

## VirtualBoxとの接続方法
### VirtualBox側の設定
- ネットワークアダプター　割り当て方式 NAT
- ポートフォワーディングルール　TCP ホストポート:2222 ゲストポート:22(SSHのwell known port)

### TeraTerm側の設定
- TCP/IP 127.0.0.1:2222
  - ipconfigのVirtual boxのところのIPv4アドレスでも良い
- TCPポート2222
- SSH接続