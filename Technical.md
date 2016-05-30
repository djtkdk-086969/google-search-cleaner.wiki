# 技術的解説

## JSON形式設定ファイル
「設定のエクスポート」機能により出力されるJSONファイルの構造を記します。

* `config` (object)
  * `quick_block` (boolean)
  * `check_for_image` (boolean)
  * `ruleset_name_with_comment` (boolean)
  * `fix_missing` (boolean)
  * `hide_moshikashite` (boolean)
  * `force_keyword_exclusion_on_suggestion` (boolean)
  * `float` (boolean)
  * `animation` (boolean)
  * `verbose` (boolean)
* `rulesets` (object)
  * `ruleset_1` (object)
    * `enabled` (boolean)
    * `name` (string)
    * `rules` (array)
      * `rule_1` (object)
        * `target` (string)
        * `type` (string)
        * `action` (string)
        * `level` (number)
        * `criteria` (string)
        * `comment` (string)
        * `enabled` (boolean)

### `config` オブジェクト
その他の機能の有効・無効を記述します。各値はすべて真偽値です。

#### `quick_block`
検索結果にクイックブロックボタンを表示

#### `check_for_image`
画像検索のチェック

#### `ruleset_name_with_comment`
プレースホルダにコメントを表示する

#### `fix_missing`
検索語句無視対策機能を有効にする

#### `hide_moshikashite`
2ページ目以降「もしかして：」を隠す

#### `force_keyword_exclusion_on_suggestion`
サジェストに「マイナス検索」を適用

#### `float`
スクロールに追従する

#### `animation`
アニメーション

#### `verbose`
デバッグ情報の出力(未使用)

### `rulesets` オブジェクト
複数の`ruleset`オブジェクトからなる連想配列です。

### `ruleset` オブジェクト
名前、有効・無効、含まれるルールを記述します。

#### `enabled` 真偽値
このルールセットが有効かどうかを記述します。

#### `name` 文字列
このルールセットの表示名を記述します。

#### `rules` 配列
複数のruleオブジェクトからなる配列です。

### `rule` オブジェクト
各ルールを記述します。

#### `target` 文字列
検出する対象を記述します。許される値は次の通りです。

* `url` (URL)
* `description` (説明文)
* `title` (タイトル)
* `suggest` (サジェスト)


#### `type` 文字列
検索方法を記述します。許される値は次の通りです。

* `domain` (ドメイン)
* `str` (文字列の部分一致)
* `str_head` (文字列の先頭一致)
* `word` (単語)
* `regexp` (正規表現)

#### `action` 文字列
ルールに合致した際の動作を記述します。許される値は次の通りです。

* `hide_absolutely` (完全に非表示)
* `hide` (非表示)
* `hide_description_warn` (警告+説明文非表示)
* `warn` (警告)
* `hide_description` (通知+説明文非表示)
* `info` (通知)
* `allow` (許可)

#### `level` 数値
レベルを記述します(通常は0を指定します。)

許される値は0以上の整数値です。それ以外を指定した際の動作は未定義です。

#### `criteria` 文字列
条件文字列を記述します。

#### `comment` 文字列
コメントを記述します。コメントの必要がない場合は `""` (空文字列)を指定してください。

#### `enabled` 真偽値
このルールが有効かどうかを記述します。

## ルールセットのエクスポート・インポート
「ルールセットの編集」における選択範囲をJSON形式でエクスポートした場合、複数の`rule`オブジェクトからなる配列が出力されます。