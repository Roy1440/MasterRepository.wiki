## Primary keyを設定する
キーはblob/text型は使えない(可変長のデータ)
alter table restaurants add primary key (no(8));
のように設定する必要がある