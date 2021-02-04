## 基本設定

### CLIで起動する方法
設定状況を確認
> systemctl list-unit-files

md.serviceがdisabledのときCUIで起動する

disableにするコマンド
> $ sudo systemctl disable gdm.service

[CUI起動方法](http://note.kurodigi.com/centos7-cuilaunch/)

### バージョン確認方法
> cat /etc/redhat-release

現在は8.1.1911(2020/6/20時点)


## 基本操作
### Windowsを跨いでコピー、ペーストしたい
どうしても使い勝手が悪いのでTera Termを用いてSSHでログインする
[参考](https://hrroct.hatenablog.com/entry/2018/03/12/140151)


## ソフトインストール

### yumとrpmの違い
- rpmはパッケージ個々に管理する
- yumはprmをまとめて管理する
- 日常ではyumでリポジトリから依存関係を管理インストールする
  - yumの後継としてdnfが登場している

## ポートの開き方について
- HTTPDやHTTPSはデフォルトではオープンになっていないため、ファイアウォールを設定する必要がある
[設定手順](https://eng-entrance.com/linux-centos-port)

## シグナルについて
[シグナル](https://harasou.jp/2017/01/23/linux-signal/)

## ソースコードからインストールの流れ
- リンクからダウンロードする
> wget url
カレントディレクトリに保存される

- ./configure
> ./configure --prefix=/usr/local
> $ ./configure --prefix=/usr/local --with-gmp=/usr/local --with-mpfr=/usr/local

各種システムコールやライブラリなどが揃っているかどうかを自動的にチェックして、適切な Makefile を生成してくれる。
