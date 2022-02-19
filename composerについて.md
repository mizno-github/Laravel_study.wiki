# composerとは

phpのパッケージ管理のシステムの一つ

## まずパッケージ管理とは

### パッケージとは

  - 特定の用途のために作成されたプログラム群。  
  パッケージを利用する事で作成するコードを少なくする事ができる。  
  laravelだとcarbonやphpunitなどがある

パッケージ同士のバージョンが合わないとエラーが起きてしまう場合がある
これを解決するのがパッケージ管理システム

## composerの機能

1. 依存性の確認  
パッケージ同士の依存関係をチェックし、合わない場合にはインストールしない
1. 一括ダウンロード　  
jsonで指定されたパッケージ、指定されたバージョンをインストールしてくれる
1. 一括アップデート  
jsonで指定されたパッケージを最新のバージョンに変更してインストールしてくれる

## compose.jsonとcomposer.lock
- composer.json  
このファイルに指定されているバージョンでインストールする

- composer.lock  
実際にダウンロードしたバージョンが書かれている

## コマンド集
- jsonをもとにパッケージをインストール（lockがある場合はlcokをもとにインストール）
```bash
$ composer install
# 一緒にcomposer.lockファイルが作成される
```
- jsonをもとにパッケージをアップデート
```bash
$ composer update
```
- compsoer.jsonにパッケージを追加
```bash
$ composer require 'パッケージ名' : 'バージョン'
```

- projectをダウンロード
```bash
$ composer create-project "compser.jsonで指定のname" project-name
# cloneとcomposer installを同時に行なってくれる
```

## composer.jsonの中身(laravel/laravelの一部を抜粋)
```javascript
{
    "name": "laravel/laravel", // create-projectのname
    "type": "project", // パッケージのタイプ。他にライブラリーなどがある
    "description": "The Laravel Framework.",// パッケージの説明
    "keywords": ["framework", "laravel"], // 検索ワード
    "license": "MIT", // ライセンス。MITライセンスはソフトウェアを自由に扱ってよい、再頒布時に著作権表示とライセンス表示を含める
    "require": { // このパッケージに必要なパッケージ。
        "php": "^8.0.2",
        "fruitcake/laravel-cors": "^2.0.5", // 2.0.5〜2.0.9の範囲でインストール
        "guzzlehttp/guzzle": "^7.2", // 7.2〜7.9の範囲でインストール
        "laravel/framework": "^9.0",
        "laravel/sanctum": "^2.14",
        "laravel/tinker": "^2.7"
    },
}
```

## その他
- laravelでの挙動について
```bash
$ composer create-project "laravel/laravel" example-project 9.0
```
でインストールした際のバージョンと
```bash
$ php artisan -V
```
した時のバージョンは必ずしも一致しない

composer.jsonの中身に下記のようなものがある
```json
"laravel/framework": "^9.0",
```
ここでlaravel/frameworkというパッケージをインストールしている  

つまり
```
$ php artisan -V
```
した時にはlaravel/frameworkのバージョンが出ていてそれは9.0〜9.9までの範囲となる

