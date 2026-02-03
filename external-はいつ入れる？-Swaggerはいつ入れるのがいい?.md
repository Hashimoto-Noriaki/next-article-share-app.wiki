今すぐ必要ではない
現状の機能は external なしで完結している。

入れるタイミング
|タイミング|externalの用途|
|---------|------------|
|画像アップロード追加時|external/storage/（Cloudinary / Supabase Storage）|
|OAuth 追加時|external/oauth/（GitHub / Google）|
|メール通知追加時|external/mail/（SendGrid / Resend）|
|X シェア追加時|external/share/（シンプルなのでなくても OK）|

おすすめの順番
1. いいね機能（DB のみ）
2. 検索機能（DB のみ）
3. ストック機能（DB のみ）
4. コメント機能（DB のみ）
---ここまで external 不要---
5. 画像アップロード → external/storage 追加
6. OAuth → external/oauth 追加

### OPenAPIを用いたスキーマ駆動開発、Swaggerはいつ入れるのがいい?
- 導入タイミングの目安
OpenAPI / Swagger

|タイミング|理由|
|---------|----|
|APIが10個以上になったら|今は管理できる規模|
|チーム開発を始めるとき|フロント・バック分業時に必須|
|外部公開APIを作るとき|ドキュメントが必要|


### Jestとplaywrightはいつやるのがいい?

- Jest（単体テスト）

|タイミング|理由|
|---------|---|
|バリデーション・ユーティリティ作成時|ロジックが複雑になったら|
|リファクタリング前壊れてないことを保証|バグ修正時再発防止のためテスト追加|
|バグ修正時|再発防止のためテスト追加|

おすすめ対象
```
- src/shared/lib/validations/*.ts
- src/lib/jwt.ts
- ユーティリティ関数
```

- Playwright（E2E テスト）

|タイミング|理由|
|--------|----|
|主要フローが安定したら|頻繁に変わると保守が大変|
|本番リリース前|最低限の動作保証|
|CIに組み込むとき|自動化の恩恵が大きい|

おすすめ対象
```
- 認証フロー（登録→ログイン→ログアウト）
- 記事投稿→一覧表示→詳細→編集→削除
- 下書き保存→公開
```
おすすめの順番
1. いいね・検索・ストック・コメント実装
2. Jest（バリデーション・JWT のテスト）
3. OpenAPI / Swagger（API ドキュメント）
4. Playwright（主要フローの E2E）
5. external（画像・OAuth）


