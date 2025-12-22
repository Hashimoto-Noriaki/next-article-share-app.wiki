問題発見
```
prisma               : 7.1.0
@prisma/client       : 6.19.0
```
バージョンが不一致です！

修正
```
npm install @prisma/client@7
```
```
npx prisma --version
```
両方 7.x.x になっているか確認

再生成 & 再起動
```
npx prisma generate
rm -rf .next
npm run dev
```
