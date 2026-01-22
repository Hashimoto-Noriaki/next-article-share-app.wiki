よくあるケース：

```
認証 → AuthProvider（ログイン状態を全体で共有）
テーマ → ThemeProvider（ダークモード切替など）
状態管理 → RecoilRoot、Provider（Redux/Zustand）
UI系 → ToastProvider（通知表示）
```

今回のプロジェクトで将来追加しそうなもの：
```tsx
export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <QueryProvider>
      <AuthProvider>      {/* ← 認証状態の共有 */}
        <ToastProvider>   {/* ← 通知機能 */}
          {children}
        </ToastProvider>
      </AuthProvider>
    </QueryProvider>
  );
}
```
ただ、今はJWTをcookieで管理しているのでAuthProviderは必須ではない