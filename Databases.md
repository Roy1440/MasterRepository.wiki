## Mysql8.0のレファレンスマニュアル
> https://dev.mysql.com/doc/refman/8.0/en/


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
