# artisanコマンド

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