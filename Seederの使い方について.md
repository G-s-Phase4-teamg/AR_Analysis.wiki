データベースに仮のデータを格納するためにSeederを設定しています。
以下の操作をターミナルで行うとデータが勝手に作られます。

1. docker-composerよりlaravel.testを実行
1. 下のコードを入力し実行

`php artisan db:seed --class=TableSeeder`

 # 

> Seederファイルの保存場所

　　　databace/seeders/TableSeeder.php
