## 基本設定

=|BOX|
 このタグに囲まれた部分は、
 [[ウィキ記法]]　が反映されなくなります。
 コピー&ペーストが簡単にできます。
||=

### CUIで起動する方法

=|BOX|

systemctl list-unit-files

||=

gmd.serviceをdisabledにするとCUIで起動する

=|BOX|
$ sudo systemctl disable gdm.service
||=


[CUI起動方法](http://note.kurodigi.com/centos7-cuilaunch/)