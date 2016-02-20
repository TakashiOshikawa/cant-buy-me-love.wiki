
##FuelPHPの機能作成時の感覚的な流れ

```
1. コントローラ作成
  cant-buy-me-love/fuel/app/classes/controller/以下にファイル作成
  (クラス名の小文字.php 例 user.php)
  アクション定義
  public function action_メソッド名
2. ビューの定義
  cant-buy-me-love/fuel/app/views/コントローラファイル名のディレクトリ/アクション名.php
  (例 views/user/list.php)
```

##FuelPHPのバージョン確認

```
oil -v
```

<br>

##ビルトインサーバーでの起動

```
oil server -h=0.0.0.0 -p=8080
```

<br>

##設定ファイルのディレクトリ

```
cant-buy-me-love/fuel/app/config/config.php
```

行った設定

```
1. 'index_file'         => false
2. 'language'           => 'ja'
3. 'encoding'           => 'UTF-8'
4. 'default_timezone'   => 'Asia/Tokyo'
5. 'profiling'          => true
```

<br>

##ルーティングファイルのディレクトリ

```
cant-buy-me-love/fuel/app/config/routes.php
```
