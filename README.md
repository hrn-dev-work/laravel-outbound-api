# 外部APIを叩くLaravel見本（モック連携と呼び出し記録）

[![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-0969da?style=for-the-badge)](./README.md) [![English](https://img.shields.io/badge/English-57606a?style=for-the-badge)](./README.en.md)

これは見本です。外のサービスへ通知を送り、送った記録を残します。本物の API キーは使いません。本物のお客さんのシステムでもありません。

**クラウドワークス / 単発**向け Laravel ポートフォリオ用サンプルです。外向き連携モジュール（既定はモック）、呼び出し記録、PHPUnit を含みます。

調査カード **S2** に合わせています: [docs/ja/sample-card-s2.md](./docs/ja/sample-card-s2.md)

| | |
|---|---|
| スタック | Laravel 12 · PostgreSQL 16 · PHPUnit（[ADR 0001](./docs/adr/0001-laravel-postgres-api.md)） |
| 課題 | 本物のベンダー鍵を入れずに、小さくテストできる外向き API 連携を示す |
| 結果 | モックの通知送信 + `outbound_calls` への保存 + health + Docker/Render |
| 公開 API | [https://laravel-outbound-api.onrender.com](https://laravel-outbound-api.onrender.com) — health 確認済み。デプロイ: [docs/ja/deploy-render.md](./docs/ja/deploy-render.md) |

目的: [docs/ja/purpose.md](./docs/ja/purpose.md) · 用語集（英語）: [CONTEXT.md](./CONTEXT.md)

ローカル（Docker）: `http://localhost:8001/api/v1/health` · ホスト: [https://laravel-outbound-api.onrender.com/api/v1/health](https://laravel-outbound-api.onrender.com/api/v1/health)

---

## ケーススタディ（提案用）

**課題**

Laravel の単発案件では「この SaaS API を呼び、動くことを示す」と頼まれることが多い。本物の鍵を入れた見本は危険で、テストの無い見本は弱い。

**方針**

1. `POST /api/v1/integrations/notify` で入力を検証し、外向き呼び出しを 1 回行う
2. 既定の `OUTBOUND_MODE=mock` は、成功したモック応答を記録する（ネットワーク無し）
3. 任意の `http` モードは、`OUTBOUND_URL` へ JSON を送り、タイムアウトを付ける
4. `GET /api/v1/integrations/outbound-calls` で、デモ用に最近の呼び出しを一覧する

**成果**

実行できる証拠: PHPUnit + `scripts/smoke.sh` + 公開 GitHub + Render 上の HTTPS。

---

## 起動

```bash
docker compose up --build -d
BASE_URL=http://localhost:8001 bash scripts/smoke.sh
docker compose exec api php artisan test
```

ホストの PHP に `pdo_pgsql` が無い場合、マイグレーションとテストは未対応です。Compose を使います。

---

## スキルセット

| 領域 | 示すこと |
|------|----------|
| バックエンド | Laravel 12 の API ルート · Eloquent · フォームリクエストの検証 |
| 連携 | 外向き HTTP クライアント · モック · 呼び出し記録 |
| 品質 | PHPUnit · smoke スクリプト · health と DB の応答確認 |
| 運用 | Docker Compose · Render Blueprint · スタック例外の ADR |

**調査タグ（S2）:** `laravel` · `rest-api` · `outbound-integration` · `testing`

エージェント向け一覧（英語）: [docs/agents/skill-set.md](./docs/agents/skill-set.md)

---

## S2 完了条件の状態

| 項目 | 状態 |
|------|------|
| Smoke / テスト緑 | Yes（ローカル Docker + ホストの `scripts/smoke.sh`） |
| README ケース | あり（このファイル） |
| 公開 URL 一式（リポジトリ + API ホスト） | Yes — [https://laravel-outbound-api.onrender.com](https://laravel-outbound-api.onrender.com) · [GitHub](https://github.com/hrn-dev-work/laravel-outbound-api) |

---

## ライセンス

MIT
