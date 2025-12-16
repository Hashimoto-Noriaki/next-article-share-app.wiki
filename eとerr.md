<img width="831" height="449" alt="スクリーンショット 2025-12-17 1 06 13" src="https://github.com/user-attachments/assets/d92f6017-581a-43fd-9fdc-1f8a0914614e" />

```
// イベントの e と区別しやすい
const handleSubmit = async (e: React.FormEvent) => {  // イベント
  e.preventDefault();
  
  try {
    // ...
  } catch (err) {  // エラー
    console.error('エラー:', err);
  }
};
```