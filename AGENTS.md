# bookshelf-api

Kotlin + Spring Boot + jOOQ + Flyway + PostgreSQL のバックエンド API。

- 検証コマンド: `docker compose up -d --wait postgres` 後に `.\gradlew.bat test`（または `make test` / `mise exec -- .\gradlew.bat test`、DB 不要コンパイル確認は `make check`）。終了後は不要なコンテナを `docker compose down` で片付ける。
- レイヤー境界: `api`（Controller/DTO）に業務ルールを書かず `application` へ、`infrastructure`（jOOQ codegen）は Repository interface 経由で呼ぶ。スキーマ変更は Flyway migration で行う。
- ドメイン規則（変更時は単体/統合テストを同期更新）: 書籍価格は 0 以上、書籍は 1 人以上の著者を持ち複数著者・複数書籍の多対多、著者生年月日は現在日以前、出版済み書籍は未出版へ戻せない。
- 公開リポジトリのため、README・docs に外部選考元や元課題 URL など汎用性を損なう情報を入れない。
