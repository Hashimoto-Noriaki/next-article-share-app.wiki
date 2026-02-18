[Next.js App Routerで破綻しない設計──本番で使えるアーキテクチャ実践ガイド](https://zenn.dev/yukionishi/articles/cd79e39ea6c172)

[【React/Vue.js】コンポーネント設計の（個人的）ベストプラクティス | Offers Tech Blog](https://zenn.dev/overflow_offers/articles/20220523-component-design-best-practice)

### ディレクトリ責務の明確化

- app/ → ルーティングのみ、薄く保つ
- features/ → ドメイン単位の司令塔
- external/ → I/O専用の外部接続層
- shared/ → 共通UI・Provider

データフロー
```
Server Template（prefetch）
  → HydrationBoundary
    → Container（Hookを呼ぶ）
      → Presenter（描画のみ）
```
設計を壊さない仕組み

- ESLintカスタムルールでimport違反を即検知
- DTOでAPIレスポンスを型保証
- テストはファイルの隣に置く