# インストール方法

## ユーザースクリプトマネージャーのインストール
本スクリプトを利用するには、最初にユーザースクリプトマネージャーのインストールが必要です。

Firefoxをお使いの方は
[Greasemonkey](https://addons.mozilla.jp/firefox/details/748)
を、Chromeをお使いの方は
[Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
をインストールしてください。

本スクリプト自体には利用統計を収集する機能はありませんが、GreasemonkeyおよびTampermonkeyには匿名の利用統計を収集する機能があります。
Greasemonkeyでは「オプトイン」をクリックしない限り有効にはなりませんが、Tampermonkeyではデフォルトで有効になっています。情報収集を好まない方は無効にすることをお勧めします。

## スクリプトのインストール

### Firefox
GreasemonkeyをインストールしたFirefoxで、`Google_Search_Cleaner.user.js`(Greasy Forkから入手した場合は`Google掃除機(仮称).user.js`)を開くとインストール画面が表示されます。表示されている内容を理解したら「インストール」をクリックしてください。

Firefoxの「ツール」→「アドオン」(またはCtrl+Shift+A)でアドオンマネージャを開き、「ユーザースクリプト」タブに「Google掃除機(仮称)」が表示されていればインストール完了です。

### Chrome
TampermonkeyをインストールしたChromeで、`Google_Search_Cleaner.user.js`(Greasy Forkから入手した場合は`Google掃除機(仮称).user.js`)を開くとインストール画面が表示されます。表示されている内容を理解したら「インストール」をクリックしてください。

ツールバーのTampermonkeyアイコンをクリックし表示されたメニューから「ダッシュボード」を開き、スクリプトの一覧に「Google掃除機(仮称)」が表示されていればインストール完了です。

## 自動更新の解除
スクリプトの仕様が突然変更される場合があるため、自動更新を無効化することをお勧めします。

### Firefox
「ユーザースクリプト」の一覧からGoogle掃除機(仮称)をダブルクリックし、「自動更新」をオフに設定してください。

### Chrome
Tampermonkeyではスクリプトごとに自動更新を無効化することができません。

全てのスクリプトの自動更新を無効化するには、Tampermonkeyダッシュボードから「設定」タブを開き、「スクリプトの更新」の「確認の間隔」を「しない」に設定してください。
