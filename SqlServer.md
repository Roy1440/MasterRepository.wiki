## Sql Server Configurator
以下サイトからExpress版をダウンロードする。
> https://www.microsoft.com/ja-jp/sql-server/sql-server-downloads

Express版は小規模向けの無料エディションであり、一部の機能制限がある。
- 定期バックアップなどのメンテナスプランが使えない
- メール機能が使えない

## Sql Server Management Studio
Sqlのテーブルを作成したりするソフト。
Configurratorのインストールの誘導に従えば、このソフトもインストールすることができる。

## ログインについて
以下の種類がある
- Windows認証
- SQL Server認証

Windows認証は(恐らくログインしようとしているPCがサーバー本体であれば)ログインIDやパスワードがなくてもログインできる。
SQL ServerはリモートでSQL Serverにログインするときに使用する。IDとパスワードが必要。

### ハマりポイント
- SQL Server認証はサーバーのプロパティのセキュリティから認証方式をSQL serverにしないとできない
- ConfiguratorからTCPを有効にしてあげる必要がある。(固定ポート1433)

## セキュリティについて
- 各テーブルにはアクセスできるユーザをセキュリティ項目から逐一設定する必要がある。
- 各テーブルに対して操作できる権限も設定してあげる必要があり、データベースロールにユーザ名を登録する必要がある。
    - (例：読み取りSELECTするだけ→db_datareaderにユーザーを追加)

## PHPを使うには
Driver for PHPをインストールすることでPHPからSQL Serverにアクセスできるようになる。
> https://docs.microsoft.com/ja-jp/sql/connect/php/microsoft-php-driver-for-sql-server?view=sql-server-ver15

1. phpinfoより、PHPのバージョンとNot thread safeかthread safeかを確認する。
2. 上記に合致するdllをC:\php\extにコピーする。(例:php_pdo_sqlsrv_74_ts_x64.dll,php_sqlsrv_74_ts_x64.dll)
3. php.ini-developmentを同じディレクトリにコピーしてphp.iniに名前を変更する。
4. php.iniに以下を追加する。(extensionが羅列されている一番下でよい)
```
extension_dir = "c:\PHP\ext"  
```
```
extension=php_pdo_sqlsrv_74_ts_x64.dll
extension=php_sqlsrv_74_ts_x64.dll
```

こんな感じで書けば、データベースにアクセスできる(作成途中)
```
<?php
ini_set('mbstring.internal_encoding' , 'Shift-JIS');
$serverName = "DESKTOP-AU5E8D9\SQLEXPRESS";
$connectionInfo = array( 
     "UID" => "userid",
     "PWD" => "passwprd",
     "Database" => "databasename",
     "CharacterSet" => "UTF-8" 
);

$conn = sqlsrv_connect( $serverName, $connectionInfo );

if( $conn === false ){
     echo "Cound not connect.\n";
     echo "aa $conn";
     die( print_r( sqlsrv_errors(), true));
}

echo "sql server connected!.\n";

$tsql = 
     "SELECT *
     FROM dbo.MachineStatusLog";

$stmt = sqlsrv_query( $conn, $tsql );

if( !$stmt ) {
     die( print_r( sqlsrv_errors(), true));
}

while( $row = sqlsrv_fetch_array( $stmt, SQLSRV_FETCH_NUMERIC)) {
     echo "$row[1] ($row[2])\n";
}

sqlsrv_free_stmt($stmt);
sqlsrv_close($conn);
?>
```