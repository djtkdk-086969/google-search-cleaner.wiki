# 完全URLの隠蔽 (2026年夏仕様変更)

## 概要
Google側で2026年夏に行われた仕様変更により、Googleにログインせずに検索した場合、検索結果ページのURLが`google.com/goto?url=...`に置換され、元のURLを確認することができなくなりました。
<img width="994" height="355" alt="goto1" src="https://github.com/user-attachments/assets/962f86f1-3d18-4c90-83db-56a28eeda334" />

## 本スクリプトにおける対応
この置換が生じた場合、スクリプト側からページの完全なURLを取得できなくなるため、本スクリプトでは以下の対応をとっています。

* 検索結果に表示されることのある部分的なURLを取得(` > ` は `/` に置換)
* 部分的URLが表示されない場合(代わりに評価数などを表示)は、空のURLとして扱う
* 取得されたものが部分的なURLであるか取得に失敗した場合は、ログに警告を表示

ログにおける警告の表示例

<img width="485" height="254" alt="goto2" src="https://github.com/user-attachments/assets/f0513181-b3bf-4fdd-844e-3a88e47fc0da" />

これにより、以下の機能制限が生じます。
* ドメイン名より細かい単位の処理を行うルール (URLに特定の文字列が含まれるものを処理するなど) は機能しない
* URLの代わりに評価数などが表示されるサイト (X, Instagram, YouTubeなど) では機能しない

この機能制限を避けたい場合は、Googleにログインした状態でご使用ください。

## 修正の不可能性
この仕様変更はSEOツールによるスクレイピングに対処するためのものとみられています。

参考情報
* https://searchengineland.com/google-confirms-deploying-goto-url-redirects-to-search-results-links-485926
* https://gigazine.net/news/20260828-google-search-goto-tracking-parameters/

また、過去には`href`に設定されるURLが隠蔽されたものであっても内部データ上(例: `W_jd`)には完全なURLが残っている場合がありましたが、そのような回避策はことごとく無効化されました。

内部データに関しての参考情報: [Google 検索ダイレクトリンク (goto リダイレクト回避) (StonedKhajiit様)](https://greasyfork.org/ja/scripts/591392-google-search-direct-links-bypass-goto)

したがって、この仕様変更が元に戻され、完全なURLに基づく処理が行えるようになる可能性は限りなく薄いものと考えています。

また、実際に`google.com/goto?`にリクエストを送信して元のURLを取得する手法は、Googleに対して機械的なリクエストを送信することにほかならず、ユーザーにbot扱いという不利益をもたらすおそれがあること、そうでなくてもそのような機械的なアクセス自体がGoogleに迷惑をかけることを意味するため、採用されることはありません。

**本スクリプトは検索結果から見たくないサイトを消すためのものであり、スクレイピングを目的としたものではありません。(重要)**