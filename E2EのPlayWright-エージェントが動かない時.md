```
npm run dev
docker compose up -d db
npx prisma migrate dev
```

# 実行コマンド
先に DB コンテナ（docker compose up db -d）と npm run dev を起動しておいてください。

```
# 全部をヘッドレスで（並列で落ちる件を避けるため 1 worker、失敗を隠さないためリトライなし）
npx playwright test --workers=1 --retries=0

# ストックだけ
npx playwright test e2e/stock.spec.ts --workers=1 --retries=0

# UI モードで見ながら
npx playwright test --ui --workers=1

npm run test:e2e
```

