# インストール（ホーム画面に追加）— お試し版 v2.3-stg

Android の Chrome で、お試し版のページ（https://akiyamanx.github.io/hw-parts-calculator-staging/ ）を開き、メニューの「アプリをインストール」または「ホーム画面に追加」を押します。名前は「COCOMI見積り・請求書（お試し）」（短い名前は「COCOMI見積(お試し)」）で、本番とは別のアプリとして並びます。

## 中身
- `manifest.webmanifest`: 名前、`id` と `scope` と `start_url` はこのリポのパス（`/hw-parts-calculator-staging/`）、`display: standalone`、192/512 のアイコンと maskable、テーマ色 `#0a9396`。
- `sw.js`（サービスワーカー）:
  - 扱うのは、このフォルダの中の同じオリジンの GET だけ。Google の認証・Drive など別オリジン、POST などには触れません。登録の scope もこのフォルダだけなので、同じ `akiyamanx.github.io` の他のアプリ（HW現調図・業務Pro）には効きません。
  - HTML・JS・manifest・アイコンは、いつもネットを先に見ます（毎回サーバーに「変わっていないか」を確認）。ネットに届かないときだけ、控えを使います。
  - 控えの名前は `hwpc-staging-<版>`。起動時に、この名前で始まる古い版の控えだけ消します（他のアプリの控えは触りません）。
  - 版を変えるときは、`sw.js` の `VERSION` を画面の版表示（`#appVer`）と合わせます（`tests/pwa-sw.cjs` が確認）。
- 保存データ（localStorage）は、サービスワーカーもインストールも触りません。同じオリジンなので、インストール後も今までのデータをそのまま使います。

## 確認の方法
`tests/pwa-sw.cjs`（偽の環境で SW の約束を確認）、`tests/e2e/pwa-e2e.js`（Chrome で installable 判定・オフライン・scope・保存データ）、`tests/e2e/pwa-update.js`（更新しても古い画面が残らないか）。

## アイコン
`node tools/make-icons.js staging`（橙の帯つき）。本番用は `node tools/make-icons.js prod`（帯なし）。
