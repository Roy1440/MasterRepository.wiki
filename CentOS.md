## 基本設定

### CUIで起動する方法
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
調査中
[参考](https://teratail.com/questions/187425)


## ソフトインストール

### yumとrpmの違い
- rpmはパッケージ個々に管理する
- yumはprmをまとめて管理する
- 日常ではyumでリポジトリから依存関係を管理インストールする