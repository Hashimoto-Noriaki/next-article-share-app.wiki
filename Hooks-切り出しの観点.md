<html><head></head><body><h1>React Hooks 切り出しガイド</h1>
<h2>概要</h2>
<p>このドキュメントでは、React コンポーネントからカスタム Hooks を切り出す際の判断基準と配置ルールについてまとめています。</p>
<hr>
<h2>Hooks に切り出すポイント</h2>
<h3>1. API呼び出し + 状態管理(useState)がある</h3>
<pre><code class="language-tsx">// ❌ Before: コンポーネント内にロジックが混在
const [isLoading, setIsLoading] = useState(false);
const [isLiked, setIsLiked] = useState(initialLiked);

const handleClick = async () =&gt; {
  setIsLoading(true);
  const res = await fetch(`/api/articles/${articleId}/like`, ...);
  // ...
};

// ✅ After: hooks に分離
const { isLiked, isLoading, toggleLike } = useLike({ articleId, initialLiked });
</code></pre>
<p><strong>対象例</strong>: <code>useLike</code>, <code>useStock</code>, <code>useCommentForm</code>, <code>useCommentItem</code>, <code>useArticleDelete</code>, <code>useNotifications</code></p>
<hr>
<h3>2. 複数コンポーネントで使い回す</h3>
<pre><code class="language-tsx">// UserDropdown, NotificationBell など複数で使う
const { isOpen, ref, toggle, close } = useDropdown();
</code></pre>
<p><strong>対象例</strong>: <code>useDropdown</code></p>
<hr>
<h3>3. テストしやすくしたい</h3>
<pre><code class="language-ts">// hooks だけテストできる
const { result } = renderHook(() =&gt; useLike({ articleId: '1', ... }));
act(() =&gt; result.current.toggleLike());
expect(result.current.isLiked).toBe(true);
</code></pre>
<p>コンポーネントの UI をレンダリングせずにロジックだけテスト可能。</p>
<hr>
<h2>切り出さなくて良いもの</h2>

パターン | 例 | 理由
-- | -- | --
表示のみ | ArticleCard, CommentList | ロジックなし
props 渡すだけ | NavigationHeader, NewArticleHeader | 状態管理なし
1箇所でしか使わない + シンプル | DraftSidebar の削除処理 | 切り出すメリット薄い
サーバーサイド | external/, actions/ | React hooks ではない
ユーティリティ関数 | formatDate, ページ番号生成 | hooks ではなく純粋関数
