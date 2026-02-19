[Next.js App Routerで破綻しない設計──本番で使えるアーキテクチャ実践ガイド](https://zenn.dev/yukionishi/articles/cd79e39ea6c172)

[【React/Vue.js】コンポーネント設計の（個人的）ベストプラクティス | Offers Tech Blog](https://zenn.dev/overflow_offers/articles/20220523-component-design-best-practice)

### ディレクトリ責務の明確化

- app/ → ルーティングのみ、薄く保つ
- features/ → ドメイン単位の司令塔
- external/ → I/O専用の外部接続層
- shared/ → 共通UI・Provider

### データフロー
```
Server Template（prefetch）
  → HydrationBoundary
    → Container（Hookを呼ぶ）
      → Presenter（描画のみ）
```
### 設計を壊さない仕組み

- ESLintカスタムルールでimport違反を即検知
- DTOでAPIレスポンスを型保証
- テストはファイルの隣に置く


### 認証・ルーティング設計
ルートグループで認証状態を分離 (guest) (authenticated) (neutral)
レイアウトでアクセス制御・共通UIを一元管理
metadataはページではなくレイアウト側に集約

### TanStack Queryの使い方
サーバーでprefetch → HydrationBoundaryでクライアントへ渡す
サーバーとクライアントで同じQueryKeyを使い二重リクエストを防ぐ
静的データはuseQueryに入れない（Server Componentで完結させる）
invalidateQueriesは影響範囲を限定して精密に使う

### Server Actionsの扱い
Actionsはランダムなpage.tsxに書かず、features/◯◯/actions/に集約
Client層（hooks）からのみ呼び出す（ESLintで強制）
Actionは薄いラッパーに留める

### 型安全性
PageProps<'/path'> LayoutProps<'/path'> で型付きルートを使う
pnpm typegen で型を再生成するフローをチームで統一

### エラー・ローディング

主要ルートに error.tsx と loading.tsx を必ず配置
1つのエラーでアプリ全体が落ちないようにError Boundaryを分散させる


### メモ
handlerのようなquery.server.tsは Server ActionやServer Componentから呼ばれる入口はなぜあるかというと、
features/ が直接 repository/ を触らないようにするための中継役。

- 問題1: ビジネスロジックがfeatures側に漏れる
シリアライズ処理（toISOString()など）をどこに書くか迷ったとき、ArticlesPageTemplate に書いてしまいがちです。するとUIとロジックが混在します。
- 問題2: 将来バックエンドを差し替えたときに影響範囲が広い
GoやRustのAPIに移行するとき、features/ 側を全部修正することになります。

handlerを挟むとこうなる
```
ArticlesPageTemplate
  → listArticlesHandler   # ここだけ差し替えればいい
    → articleRepository
      → Prisma
```
features/ は「誰を呼ぶか」だけ知っていればよく、「どう実装されているか」を知らなくて済みます。

