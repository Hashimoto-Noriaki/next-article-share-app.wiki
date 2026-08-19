---
title: Next.js（App Router）に@sentry/nextjsを導入した手順とハマりどころ
tags:
  - Next.js
  - Sentry
  - TypeScript
  - Vercel
  - フロントエンド
private: false
---

## はじめに

Rails API（backend）にSentryを導入した記事の続編です。今回はフロントエンド（Next.js 16 / App Router / Vercelデプロイ）側に `@sentry/nextjs` を導入した手順をまとめます。単なる導入だけでなく、実際に手を動かして詰まったポイント（環境判定・広告ブロッカー対策・古いブランチの罠）も書いておきます。

## 前提

- Next.js 16.2（App Router）
- Vercelにデプロイ
- Vitest + Testing Library でテスト

## 1. パッケージの追加

```bash
pnpm add @sentry/nextjs
```

## 2. next.config.tsをwithSentryConfigでラップ

```ts
// next.config.ts
import { withSentryConfig } from "@sentry/nextjs";
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  // VercelはNODE_ENVをPreview/Productionいずれのビルドでも"production"にするため、
  // Sentryの送信可否はVERCEL_ENVで判定する。クライアントから参照できるようここで注入する
  env: {
    NEXT_PUBLIC_VERCEL_ENV: process.env.VERCEL_ENV,
  },
};

export default withSentryConfig(nextConfig, {
  org: process.env.SENTRY_ORG,
  project: process.env.SENTRY_PROJECT,
  silent: true,
  widenClientFileUpload: true,
  disableLogger: true,
  // 広告ブロッカーによるSentry ingestドメインへの直接送信ブロックを避けるため、
  // 自ドメイン経由でイベントを中継する
  tunnelRoute: "/monitoring",
});
```

ここで2つハマりどころがありました。

### ① `NODE_ENV` では本番とPreviewを区別できない

Vercelは、Production環境だけでなくPreviewデプロイのビルドでも `NODE_ENV=production` になります。そのため「`NODE_ENV === "production"` のときだけSentryを有効化する」という素朴な実装だと、PRごとのPreview環境でもエラーが本番プロジェクトに飛んでしまいます。

代わりにVercelが提供する `VERCEL_ENV`（`"production"` / `"preview"` / `"development"`）を使います。ただし `VERCEL_ENV` はサーバー専用の環境変数でクライアントからは見えないため、`next.config.ts` の `env` オプションで `NEXT_PUBLIC_VERCEL_ENV` として明示的にクライアントへ橋渡しする必要があります。

### ② 広告ブロッカー対策（tunnelRoute）

多くの広告ブロッカーは `*.sentry.io` のような既知のトラッキングドメインへのリクエストをブロックします。デフォルト設定だとブラウザから直接Sentryのingestエンドポイントへ送信するため、これらの環境ではエラーが届きません。`tunnelRoute` を設定すると、Sentryへのリクエストが一旦自ドメイン（`/monitoring`）を経由してからSentryに転送されるようになり、広告ブロッカーに検知されにくくなります。

## 3. 3ランタイム分の初期化ファイルを用意する

Next.jsはNode.jsランタイム・Edgeランタイム・ブラウザ（クライアント）で実行環境が分かれているため、Sentryもそれぞれ個別に初期化します。

```ts
// src/instrumentation.ts
import * as Sentry from "@sentry/nextjs";

export async function register() {
  if (process.env.NEXT_RUNTIME === "nodejs") {
    await import("./sentry.server.config");
  }

  if (process.env.NEXT_RUNTIME === "edge") {
    await import("./sentry.edge.config");
  }
}

export const onRequestError = Sentry.captureRequestError;
```

```ts
// src/sentry.server.config.ts / src/sentry.edge.config.ts / src/instrumentation-client.ts（共通）
import * as Sentry from "@sentry/nextjs";
import { sentryInitOptions } from "./sentry.shared-config";

Sentry.init(sentryInitOptions);
```

初期化オプションは1箇所にまとめておくと、3ファイルへ同じ設定をコピペせずに済みます。

```ts
// src/sentry.shared-config.ts
// VercelはPreview/Productionいずれのビルドでも NODE_ENV="production" になるため、
// Sentryへの送信可否は NEXT_PUBLIC_VERCEL_ENV（next.config.ts で VERCEL_ENV から注入）で判定する。
// DSN未設定時はSentry SDK自体が送信をno-opするため、ここでは明示的なガードを行わない。
export const sentryInitOptions = {
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.1,
  enabled: process.env.NEXT_PUBLIC_VERCEL_ENV === "production",
};
```

`onRequestError = Sentry.captureRequestError` を `instrumentation.ts` にエクスポートしておくと、サーバーサイドで発生したリクエストエラーをSentryに自動送信できます。

## 4. Reactのレンダリングエラーを拾う（global-error.tsx）

App Routerでは、ルートレイアウトより上位で発生した例外を捕捉するために `app/global-error.tsx` を使います。ここでSentryへの送信も行います。

```tsx
// src/app/global-error.tsx
"use client";

import * as Sentry from "@sentry/nextjs";
import NextError from "next/error";
import { useEffect } from "react";
import "./globals.css";

export default function GlobalError({
  error,
}: {
  error: Error & { digest?: string };
}) {
  useEffect(() => {
    Sentry.captureException(error);
  }, [error]);

  return (
    <html lang="ja">
      <body>
        <NextError statusCode={0} />
      </body>
    </html>
  );
}
```

`instrumentation.ts` の `onRequestError` はサーバー側のリクエスト処理中のエラーを、`global-error.tsx` はクライアント側のレンダリングエラーを拾う、という役割分担になっています。

## 5. テストを書く

Vitest + Testing Libraryで、設定値とエントリーポイントの初期化、`global-error.tsx` のSentry送信をそれぞれ検証しました。

```ts
// src/sentry.shared-config.test.ts（抜粋）
it("NEXT_PUBLIC_VERCEL_ENVがproductionの場合のみenabledがtrueになる", () => {
  vi.stubEnv("NEXT_PUBLIC_VERCEL_ENV", "production");
  // ...
});
```

```tsx
// src/app/global-error.test.tsx（抜粋）
it("エラー発生時にSentryへ例外を送信する", () => {
  const error = new Error("boom");
  render(<GlobalError error={error} />);
  expect(captureExceptionMock).toHaveBeenCalledWith(error);
});
```

## 6. デプロイ設定（Vercel）

- `NEXT_PUBLIC_SENTRY_DSN` … ブラウザに露出するため、backendの `SENTRY_DSN` とは別変数・別Sentryプロジェクトで発行する
- `SENTRY_ORG` / `SENTRY_PROJECT` / `SENTRY_AUTH_TOKEN` … ビルド時にソースマップをSentryへアップロードするために必要

フロントとバックエンドのエラーを同じSentryプロジェクトに混ぜると、どちらのエラーか分かりにくくなるため、プロジェクトを分けるのがおすすめです。

## おまけ：長生きしたブランチが古いmasterを引きずっていた話

今回、backend側のSentry対応は先にPRをマージ済みで、同じ `chore/sentry` ブランチにそのままフロントエンド分のコミットを積み足していました。ところが、いざPRを作ろうとしたところ、ローカルテストが原因不明の失敗をする現象に遭遇しました。

調べてみると、原因はSentryとは無関係でした。このブランチが分岐した後に `master` 側で別PRとしてマージされていた「Vitestがe2eテストのファイルまで誤って実行してしまう」バグ修正を、ブランチ側が一度も取り込んでいなかったのです。

- PRが1つマージされた後も同じブランチ名を使い回すと「もうマージ済みだから同期しなくていい」という思い込みが生まれやすい
- 結果としてそのブランチだけ`master`から数週間分（15コミット以上）取り残されていた

対策はシンプルで、PRを出す前に `git merge origin/master` を実行して最新化してから進めました。トランクベース開発・短命ブランチの方針を採っているプロジェクトでは、「1つのPRがマージされたら、そのブランチの役目は終わり」と割り切って、後続の作業は新しいブランチを切る方が安全だと再認識しました。

## まとめ

- `@sentry/nextjs` はclient/server/edgeの3ランタイムでそれぞれ初期化が必要
- 送信可否の判定は `NODE_ENV` ではなく `VERCEL_ENV` を使う（Preview環境の誤送信を防ぐ）
- `tunnelRoute` で広告ブロッカー対策をしておくと取りこぼしが減る
- `global-error.tsx` でReactのレンダリングエラーも拾っておく
- 長生きしたブランチに追加作業を続けるときは、`master`との差分を定期的に確認する