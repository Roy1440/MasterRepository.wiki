# GitHubとの連携
## SSHで接続する方法
SSHで接続しないとリモートレポジトリにプッシュすることはできない

### 秘密鍵と公開鍵を生成する

```
$ ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/(username)/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```
- 以下のように鍵名を指定することができる
```
Enter file in which to save the key (/Users/(username)/.ssh/id_rsa):id_git_rsa
```

### GitHubに鍵を登録する

右上のSettingsからSSH and GPG KEYSを選択する
先ほど生成した公開鍵をコピーして登録する

### SSHのConfigを設定する
```
$ vim /Users/ts/.ssh/config
```

```
Host github.com
  HostName github.com
  IdentityFile ~/.ssh/id_rsa_github #秘密鍵を指定
  User git
  Port 22
```
- Hostは.comをつけないといけない？
- Port番号は22(SSHのウェルノウンポート)を指定しないと繋がらなかった
  - localhostで別のポート番号を指定していたから！？

権限がないときは次のように設定する
```
$ chmod 600 ~/.ssh/config
```

### SSHで接続する
```
$ ssh -T git@github.com
Hi mackerel7! You've successfully authenticated, but GitHub does not provide shell access.
```

参考URL
> https://qiita.com/shizuma/items/2b2f873a0034839e47ce

> git pull git@github.com:Roy1440/MasterRepository.wiki.git

> https://yoshiyoshifujii.hatenablog.com/entry/2014/08/12/230144

## GitHubWikiと連携する方法
### リポジトリパスに別名を設定する
```
git remote add git@github.com:Roy1440/MasterRepository.wiki.git
```

