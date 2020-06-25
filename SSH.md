## 概要

Secure Shellの略。安全にサーバーに接続するためのプロトコル。ftpとは異なり、暗号化されており安全性が確保されている。
SSLはWebサイトの表示を取り扱っているという点で異なる。

[参考](https://www.kagoya.jp/howto/rentalserver/ssh/)

## 鍵生成方法
1. クライアント側(Windows)からPowerShellでssh-keygen　で鍵を作成

　　　users/hoge/.ssh/以下に鍵が作成される

2. サーバー側に鍵を転送する

　　scp C:\Users\hoge\.ssh\id_rsa.pub hoge@localhost:~/.ssh/authorized_keys　

    ssh -i C:/Users/username/.ssh/id_rsa  name@localhost -p 2222


    [鍵認証で接続する](https://knowledge.sakura.ad.jp/3543/)