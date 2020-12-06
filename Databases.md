## 設定データの格納場所
> /etc/my.cnf.d

## データベースのデータ格納場所
- mysql_server.cnfを見れば分かる
> datadir=/var/lib/mysql

## Mysql8.0のレファレンスマニュアル
> https://dev.mysql.com/doc/refman/8.0/en/

## 使い方
|使い方|コマンド|
|-|-|
|ログイン|mysql -u USENAME -p|
|データベース一覧|show databases;|
|テーブル一覧|show tables;|
|データベース作成|create database NAME;|
|データベース削除|drop database NAME;|
|データベース切り替え|use NAME;|
|現在のデータベース確認|select database();|
|テーブルの構造を見る|desc NAME;|

## データベースの大文字小文字について
- データベースの大文字と小文字は区別されない

## Primary keyを設定する

テーブル作成時にキーを指定すると手っ取り早い
```
create table staff(id int not null primary key, name varchar(10));
```

キーはblob/text型は使えない(可変長のデータ)
次のようにキーに設定したいカラムの長さを設定する必要がある
```
ALTER TABLE columnname ADD PRIMARY KEY (column(8));
```

## カラムの順序を変更する
```
ALTER TABLE column MODIFY no TEXT FIRST;
```
```
ALTER TABLE column MODIFY no TEXT AFTER precoulmn;
```

## シーケンスに関して
- Mysqlには無い(AUTO_INCREMENTが使える)
- 自動で採番するときなどに使う

mysqlの代替案
> https://qiita.com/Nyokki/items/c68dddff2368c557c4bf

代替案として挙げられているLAST_INSERT_IDの挙動に関して
> http://sairoutine.hatenablog.com/entry/2015/01/25/010557

## ストレージエンジンとは
- データ処理をするときに、実データにアクセスするための機能部分のこと
  - MySQLでは「MySQLサーバ」もしくは「MySQLデーモン」という
  - ストレージエンジンをテーブルごとに選択できるのがMySQLの特徴
> https://thinkit.co.jp/free/article/0608/1/1/

## 表毎にストレージエンジンを確認する
```
show table status \G
```
Gは縦に表示する

## mysqlとPHPの連携
> https://blog.codecamp.jp/php-mysql