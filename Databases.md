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