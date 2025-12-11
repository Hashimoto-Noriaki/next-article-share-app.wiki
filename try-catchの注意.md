```tsx
// どちらでも OK
catch (_) {
  setServerError('ログインに失敗しました')
}

// または
catch {
  setServerError('ログインに失敗しました')
}
```

![スクリーンショット 2025-12-10 0.40.41.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/ab1bb4a2-ba01-4216-a828-83aca6391fa4.png)