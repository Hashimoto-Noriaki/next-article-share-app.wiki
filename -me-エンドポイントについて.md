多くのAPIで /me が使われています。
```
GitHub API:        GET /user (現在のユーザー)
Facebook API:      GET /me
Google API:        GET /oauth2/v1/userinfo
Slack API:         GET /users/me
Discord API:       GET /users/@me
Spotify API:       GET /me
Twitter API:       GET /account/verify_credentials
Microsoft Graph:   GET /me
```

## なぜ `/me` なのか？

### 理由1: 「自分自身」を表す
```
GET /api/users/me     → 「私」のプロフィール
GET /api/users/123    → 「ユーザーID:123」のプロフィール