OAuth（Google/GitHubログイン）が必要になったらNextAuth検討

# 移行で変わるもの
|現状|NextAuth.js 導入後|
|----|-----------------|
|lib/jwt.ts|不要（削除）|
|api/auth/login/route.ts|NextAuth が管理|
|api/auth/signup/route.ts|残す（メール登録用）|
|api/auth/logout/route.ts|NextAuth が管理|
|actions/auth.ts|signOut() に変更|
|Cookie 管理|NextAuth が自動管理|

```
📝 TODO: NextAuth.js 導入
- Google / GitHub ログイン追加
- メール/パスワード認証は残す（Credentials Provider）
- lib/jwt.ts は削除予定
```