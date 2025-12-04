# Supabaseとは
Next.jsを用いたTypeScriptの開発の時などに使用するBaaS（Backend as a Service）のサービスで***バックエンドの役割を担うサービス***です。

[Supabase公式ドキュメント](https://supabase.com/)

# Supabase
1ヶ月とかDBが動かないとPauseになる。
画面から 「Resume project」ボタンを押して復活させた。
新規登録などもできなかった。

# Prismaとは
ORMの***DBの管理や操作***に使います。TypeScriptのみの開発などでもよく使われます。

[Prisma公式ドキュメント](https://www.prisma.io/)

# Supabaseのプロジェクト作成
公式ドキュメントに入ったら Start your projectをクリックして新規で登録してください。
GitHubのアカウントあればそこ経由で登録してもいいと思います。
ここから新しくプロジェクトを作ってください。

DBのパスワードは.envとかにコメントで記載でもいいかなと思います。
以下の画像みたいになるかと思います。
今がプロジェクト起動中の状態で、上のConnectをクリックします。
(画像は2025年10月25日現在)

![スクリーンショット 2025-10-25 11.26.30.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/dcc03ac4-256a-4cc1-9fc1-e6455d391328.png)

***Connection String***を選択してURLを取得してください。(ここではURLは画像に載せていないです。)

![スクリーンショット 2025-10-25 11.31.07.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/9094a8f7-74c4-4ec1-86aa-113bfc4e081e.png)

.envで設定していきます。
```.env
DATABASE_URL = ******
```