## Mysql8.0のレファレンスマニュアル
> https://dev.mysql.com/doc/refman/8.0/en/


## Primary keyを設定する
キーはblob/text型は使えない(可変長のデータ)
次のようにキーに設定したいカラムの長さを設定する必要がある

```
alter table tablename add primary key (column(8));
```