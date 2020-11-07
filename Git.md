## GitHubとの連携
### GitWikiをGitと連携させる
- SSHで接続しないとリモートレポジトリにプッシュすることはできない

1. 秘密鍵と公開鍵を生成する
```
$ ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/(username)/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```
以下のように鍵名を指定することができる
```
Enter file in which to save the key (/Users/(username)/.ssh/id_rsa):id_git_rsa
```

2. GitHubに鍵を登録する

  - ssh_configでgithubがホストのSSH接続設定でポート番号を22にしたら接続できるようになった。
    - localhostで別のポート番号を指定していたから！？

> https://qiita.com/shizuma/items/2b2f873a0034839e47ce

> git pull git@github.com:Roy1440/MasterRepository.wiki.git

> https://yoshiyoshifujii.hatenablog.com/entry/2014/08/12/230144