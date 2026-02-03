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

### OPenAPIを用いたスキーマ駆動開発、Swaggerはいつ入れるのがいい?Jestとplaywrightはいつやるのがいい?

- 導入タイミングの目安
OpenAPI / Swagger

|タイミング|理由|
|---------|----|
|APIが10個以上になったら|今は管理できる規模|
|チーム開発を始めるとき|フロント・バック分業時に必須|
|外部公開APIを作るとき|ドキュメントが必要|

