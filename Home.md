# Laravel
## 参考サイト

- [公式](https://laravel.com/)
- [ドキュメント](https://readouble.com/)
- [PHPマニュアル](http://php.net/manual/ja/index.php)
- [Laravel の publicフォルダの階層を移動させたい - Qiita](https://qiita.com/matsuoshi/items/b0dceb9b380a9282719a)

--------------------------------------------------------

## artisanコマンド

コマンドはすべてWSLコンソールで実行するものとする

http://localhost:8000/ でアクセスできるローカルサーバーを立ち上げる

```bash
php artisan serve
```

現在のルーティング一覧

```bash
php artisan route:list
```

コントローラー作成

```bash
php artisan make:controller XxxController
```

CRUD付きコントローラー作成

```bash
php artisan make:controller XxxController --resource
```

モデル定義とマイグレーション定義ファイル作成（テーブル作成）  
モデル名は単数で書く（テーブル名は複数体になる）

```bash
php artisan make:model Xxxxx --migration
```

マイグレーション定義ファイル作成（テーブル作成）

```bash
php artisan make:migration create_hogehoges_table --create=hogehoges
```

マイグレーション定義ファイル作成（テーブル更新）

```bash
php artisan make:migration add_hogehoges_table --table=hogehoges
```

マイグレーション実行

```bash
php artisan migrate
```

マグレーション実行を一つもどす

```bash
php artisan migrate:rollback
```

マイグレーション実行をすべて戻す

```bash
php artisan migrate:reset
```

--------------------------------------------------------

## WEBページ作成
### MVC

1. コントローラーを作成
2. ビューを作成
3. コントローラーからビューを返す
4. ルーターにパスとコントローラーを紐づける
