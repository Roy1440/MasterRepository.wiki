## Wiki
### ページリンクの張り方
[ページA](URL)でページAのリンクを張ることができる

## GitLabとの違いについて
- プライベートレポジトリの無償利用
  - GitLabは利用可能。GitHubは不可能だったが可能になった

  - GitHubはWikiを無償で利用できない

## vscodeとgithubの連携

- windowsにgit for windowsをインストール
  - configでユーザーネームとメールアドレス等を設定す
  - git initでクローンしたレポジトリの格納先フォルダを初期化しておく


- SSHで接続しないとリモートレポジトリにプッシュすることはできない
  - ssh_configでgithubがホストのSSH接続設定でポート番号を22にしたら接続できるようになった。
    - localhostで別のポート番号を指定していたから！？

> https://qiita.com/shizuma/items/2b2f873a0034839e47ce

> git pull git@github.com:Roy1440/MasterRepository.wiki.git

> https://yoshiyoshifujii.hatenablog.com/entry/2014/08/12/230144


## vscodeとの連携(工事中)
- vscodeを再起動する
- source controlより先ほどの格納先フォルダを開く
- git clone git clone https://github.com/Roy1440/MasterRepository.wiki.git でクローンできる
