## 概要
Microsoftが提供するエディタ。Visual StudioはIDEであるのに対して、VSCodeはエディタであり、欲しい機能を拡張機能としてインストールする。動作が軽い。

## Remote Development
Remote Development機能を提供しておりクロスプラットフォームでソフトの開発を行える。リモートマシンにあるファイルをローカルマシンからVSCodeを通じて操作し、リモートマシンに実行させることができる

## SSH接続方法
CentOs on VirtualBoxにSSHで接続してみた。
VirtualBoxの設定はTeraTermと同様

VScodeのターミナルから
> ssh $USER@localhost -p 2222

で接続できることを確認する。

次にSSH FSをインストールしてコマンドパレットに

> SSH FS: Create a SSH FS configuration

と入力して

```
Host: localhost
Port: 2222
Root: /home/$USER
Username: $USER
Passward: $PASSWARD
その他: 設定の必要なし
```

と設定する。
パスワードはtrueと打てば、接続するたびに入力する仕様になるらしいが、うまくいかない。。
暗号かぎを登録すればパスワード不要らしいが未確認

[参考](https://qiita.com/niba2828/items/52bd7c54f19ac54695bb)