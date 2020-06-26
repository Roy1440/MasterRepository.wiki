## 概要
Microsoftが提供するエディタ。IDEであるVisual Studioとは異なり、ビルドやデバッグを行うためには必要なソフトや拡張機能をインストールして各自で設定する必要がある。動作が軽い。

## 設定ファイルについて

|名称|パス|フォルダ名|
|-|-|-|
|vscode全体のユーザー設定(規定値)|なし|なし|
|vscode全体のユーザー設定|C:\Users\Username\AppData\Roaming\Code\Use|settings.json|
|ワークスペースのユーザー設定|任意の場所|[${WorkSpaceFolder}].code-workspace内のsettings.json|
|フォルダ単位のユーザー設定|フォルダ.vscode|settings.json|

[参考](https://prius.cc/itya/20181218_vscode-workspace)


- tasks.json (build instructions)
  - ビルド時に実行する内容を指定する
  - インクルードするフォルダを追加するときは-Iオプションを使う


- launch.json (debugger settings)


- c_cpp_properties.json (compiler path and IntelliSense settings)
  - ここにあるIncludePathは、IntelliSenseを機能させるためにある。例:F12でそのフォルダに飛ぶ等

> You only need to add to the Include path array setting if your program includes header files that are not in your workspace or in the standard library path.

.cを開いているときにF5を押すと実行するjsonファイルと変更内容が反映される気がする。。。

[参考](https://code.visualstudio.com/docs/cpp/config-mingw)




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

[参考](https://qiita.com/niba2828/items/52bd7c54f19ac54695bb)


## Remote Developmentについて

Remote Development機能を提供しておりクロスプラットフォームでソフトの開発を行える。リモートマシンにあるファイルをローカルマシンからVSCodeを通じて操作し、リモートマシンに実行させることができる

.ssh/configを以下のように設定する
```
Host localhost
    HostName 127.0.0.1
    User USERNAME_ON_LINUX
    Port 2222
    IdentityFile C:/Users/USERNAME_ON_WINDOWS/.ssh/id_rsa
```
接続時に出てくるOSの選択画面でLINUXを選択すると繋がった。(この選択をしていなかったから最初繋がらなかったっぽい、、、)

それでもつながらないときは以下の項目などを確認する
- host側がインターネットが繋がること　ping google.co.jpなど
  - 最初接続時、vscode serverをインストールするときに必要らしい
- hostとclientがともにHTTPSに有効であること(Firewallの設定、そもそもインストールされているかどうか)

[vscodeSSHの記載](https://code.visualstudio.com/docs/remote/ssh)

[vscodeリモートのトラブルシューティングの記載](https://code.visualstudio.com/docs/remote/troubleshooting)

