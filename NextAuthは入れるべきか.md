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

