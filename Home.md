# Laravel
## 参考サイト

- [公式](https://laravel.com/)
- [ドキュメント](https://readouble.com/)
- [PHPマニュアル](http://php.net/manual/ja/index.php)
- [Laravel の publicフォルダの階層を移動させたい - Qiita](https://qiita.com/matsuoshi/items/b0dceb9b380a9282719a)

--------------------------------------------------------

## 開発環境構築
### WSLインストール

- Windows10 にWSLの機能を有効化
- MicrosoftStoreからUbuntu 18.4をインストール

### 実行環境インストール

- 必要なサーバーやツールをパッケージからインストールする

```bash
sudo apt install apache2
sudo apt install mysql-server
sudo apt install php
sudo apt install php-mbstring php-tokenizer php-bcmath php-pdo php-xml php-ctype php-json php-mysql php-zip php-curl
sudo apt install zip unzip
sudo apt install curl
```

### Composerインストール

Composerコマンドを使用できるようにパスが通った場所にインストールする

```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
sudo chmod +x /usr/local/bin/composer
```

### サーバー起動

WSLにインストールしたサービスは自動起動しないのでそれぞれ起動しておく

```bash
sudo service apache2 start
sudo service mysql start
```

--------------------------------------------------------

## Laravelプロジェクト作成
### プロジェクト作成

カレントフォルダにプロジェクト名のフォルダを作成しLaravelファイル一式をダウンロードする

```bash
composer create-project --prefer-dist laravel/laravel プロジェクト名
```

### Laravel-adminインストール

DBを作成しておく

```sql
create database DB名 default character set utf8;
```

.env にDB設定反映

```
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=DB名
DB_USERNAME=root
DB_PASSWORD=root
```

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
