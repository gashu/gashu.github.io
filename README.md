# gashu.github.io

`https://gashu.github.io/` のルートサイト用リポジトリです。
Android アプリ「株暦（Kabureki）」の Android App Links 検証ファイル（`.well-known/assetlinks.json`）を配信しています。

## Google Play 公開版の SHA-256 を追加する手順（スマホから完結）

現在は GitHub Actions でビルドするデバッグ APK 用の署名鍵 SHA-256 を登録しています。
Google Play 公開後にストア版でもブラウザを挟まず直接アプリを起動させるには、以下の手順で Play アプリ署名鍵の SHA-256 を追加してください。

1. Google Play Console の「テストとリリース」→「設定」→「アプリの署名」から、**アプリ署名鍵証明書**の `SHA-256 証明書フィンガープリント` をコピーする
2. GitHub のブラウザ画面で `.well-known/assetlinks.json` を開き、編集ボタンから `sha256_cert_fingerprints` の配列に 1 行追加して保存する
