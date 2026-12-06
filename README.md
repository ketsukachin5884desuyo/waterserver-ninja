# waterserver-ninja

「サーバー水、ほんとのところ」（ウォーターサーバー検証サイト）の Ninja ホームページデプロイ用リポジトリ。

- サイト名：サーバー水、ほんとのところ
- URL：https://waterserver.nomaki.jp/（2026-12-06 単独公開の決定により、このドメインで確定として扱う）
- 構成：`site/` 以下が公開ファイル一式（トップ＋場面別5ページ＋検証の物差し＋方式の比較＋向かない用途＋運営者について＝10ページ、sitemap.xml、robots.txt）
- デプロイ：`main` への push で GitHub Actions（`.github/workflows/deploy.yml`）が `site/` を curl FTPS で Ninja サーバーへアップロードする
- 必要な Secrets：`FTP_SERVER` / `FTP_USERNAME` / `FTP_PASSWORD`（スペース取得後に登録する。未登録の間はデプロイを実行しない）
- 正本と分割スクリプト：`~/workspace/waterserver-site/`（BUILD-BRIEF.md、split/）
