もしエディタに機能追加（太字ボタン、リンク挿入など）が増えたら
```
MarkdownEditor/
├── MarkdownEditor.tsx
├── ImageUploadButton.tsx
├── useImageUpload.ts
├── useDropzone.ts          # ← D&D/ペーストを分離
├── EditorToolbar.tsx       # ← ツールバーを分離
└── index.tsx
```