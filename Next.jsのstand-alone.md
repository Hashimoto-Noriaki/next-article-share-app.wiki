 Next.js の output: 'standalone' とは                                               
                                                                                   
  通常の next build は .next/ フォルダを生成しますが、node_modules                   
  全体が実行に必要です（数百MB）。                                                   
                                                                                     
  output: 'standalone' を設定すると、Next.js が本番実行に必要なファイルだけを        
  .next/standalone/ に集約してくれます。                                             
                                                                                     
```  
.next/standalone/
    server.js          ← 単体で起動できるサーバー                                    
    node_modules/      ← 必要な依存だけ（大幅に軽量）                                
                                                                                     
  これにより：                                                                       
  - Dockerイメージが軽量になる（数百MB → 数十MBレベルの削減）                        
  - node server.js の1コマンドで起動できる                                           
                                          
  既存の Dockerfile がこの構成を前提にしています：                                   
                                                                                     
  # .next/standalone をそのままコピーしている
  COPY --from=builder /app/.next/standalone ./                                       
  COPY --from=builder /app/.next/static ./.next/static
                                                                                     
  CMD ["node", "server.js"]  ← standalone の起動方法                                 
   
  output: 'standalone' がない状態でこの Dockerfile をビルドすると .next/standalone/  
  が生成されないため、node server.js が見つからずコンテナ起動に失敗します。
```