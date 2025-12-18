## .gitignoreを忘れない

https://github.com/Hashimoto-Noriaki/next-article-share-app/pull/132#issue-3743700545

## Playwright の設定構造
Playwright の defineConfig は大きく分けて 2種類の設定があります。

### ① ランナー全体の設定（テストの実行方法）

トップレベルに置くもの
```
testDir
timeout
retries
reporter
projects
```
***テストをどう回すか***

### ② ブラウザ（page / context）の設定
```use```の中に置くもの

```
baseURL
headless
viewport
storageState
screenshot
trace
```

### use に入れるメリット（実務的）
① project ごとに変えられる
```
projects: [
  {
    name: 'chromium',
    use: { baseURL: 'http://localhost:3000' },
  },
  {
    name: 'staging',
    use: { baseURL: 'https://stg.example.com' },
  },
]
```

② 環境別に切り替えやすい
```
use: {
  baseURL: process.env.E2E_BASE_URL ?? 'http://localhost:3000',
}
```

### 公式思想（要点）

***Playwright は「ブラウザの挙動に影響するものは use に入れる」という設計思想***です。

