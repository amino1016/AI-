# 202601: AIご案内係（Laravel + MySQL）ローカルDocker基盤

このディレクトリは、要件定義の技術スタック（Laravel 11 / MySQL 8 / docker-compose）に合わせた **完全ローカル実行**前提の開発用基盤です。

現時点では **Difyは同梱しません（AIはモック想定）**。ただし、後でDify/LM Studioへ切り替えられるように環境変数の枠を用意しています。

## 前提

- Docker Desktop（Linux Engine）

## 起動手順

1) 環境変数ファイルを作成

- `202601/.env.example` を `202601/.env` にコピーしてください。

2) 起動

```bash
cd 202601
docker compose up --build
```

初回起動時は `laravel-app` が以下を自動実行します。

- `./laravel` 配下に `.env` が無ければ `.env.example` から作成
- `composer install`
- `php artisan key:generate`（初回のみ）
- `php artisan migrate`
- `php artisan serve`

## アクセス先

- Laravel: `http://localhost:8000`
  - ヘルスチェック: `http://localhost:8000/up`
- Adminer（DB確認）: `http://localhost:8080`
  - System: `MySQL`
  - Server: `mysql`
  - Username/Password/Database: `202601/.env` の `MYSQL_*` を参照

## Dify / LM Studio（将来用の枠）

- LM Studioは企画書通り **ホストで起動**し、コンテナから `host.docker.internal` 経由で接続します。
- `.env` の `LMSTUDIO_BASE_URL` を必要に応じて変更してください。
- Difyは今回同梱していません（`DIFY_BASE_URL`, `DIFY_API_KEY` は将来用）。
