# 学習メモ保存機能のバックエンド実装ガイド
## 設計案1（フォーム送信 + サーバー保存）の実装手順

---

## 【全体の流れ】

```
1. Manusプロジェクトをバックエンド対応にアップグレード
   ↓
2. HTMLを修正（フォーム化）
   ↓
3. データベーススキーマを定義
   ↓
4. バックエンドAPIエンドポイントを作成
   ↓
5. テストして動作確認
```

---

## 【ステップ1】Manusプロジェクトをバックエンド対応にアップグレード

### 現在の状況
- 現在のプロジェクト：純粋なHTML/CSS（静的サイト）
- 必要な機能：データベース + APIサーバー

### 実装方法

Manusの`webdev_add_feature`コマンドを使用して、バックエンド機能を追加します。

```bash
# コマンド例（Manus内で実行）
webdev_add_feature "web-db-user"
```

このコマンドにより、以下が自動的に追加されます：
- Express.jsサーバー
- SQLiteデータベース
- Drizzle ORM（データベース操作ライブラリ）
- 基本的なAPI構造

---

## 【ステップ2】HTMLを修正（フォーム化）

### 修正前の学習メモセクション

```html
<section id="learning" class="section learning-section">
    <h2>私の学習メモ</h2>
    
    <div class="learning-note">
        <h3>このサイトを読んで理解できたこと</h3>
        <p class="learning-placeholder">
            ここに自分の言葉で「わかったこと」を書きます。
        </p>
    </div>
    <!-- ... その他のメモ ... -->
</section>
```

### 修正後の学習メモセクション

```html
<section id="learning" class="section learning-section">
    <h2>私の学習メモ</h2>
    <p class="section-intro">
        このセクションは「自分の学習を記録する場所」です。
        上のコンテンツを読んで、自分の言葉で理解を記録してみてください。
    </p>

    <!-- フォーム開始 -->
    <form method="POST" action="/api/learning-memo" class="learning-form">
        
        <div class="learning-note">
            <h3>このサイトを読んで理解できたこと</h3>
            <textarea 
                name="understood" 
                placeholder="ここに自分の言葉で「わかったこと」を書きます。完璧に理解していなくても大丈夫。"
                rows="5"
            ></textarea>
        </div>

        <div class="learning-note">
            <h3>まだ腑に落ちていない点・疑問</h3>
            <textarea 
                name="questions" 
                placeholder="ここに「よくわからなかったこと」「もっと知りたいこと」を書きます。"
                rows="5"
            ></textarea>
        </div>

        <div class="learning-note">
            <h3>実際に飲んだコーヒーとの結びつき</h3>
            <textarea 
                name="experience" 
                placeholder="ここに「実際に飲んで感じたこと」「このサイトの内容と照らし合わせて気づいたこと」を書きます。"
                rows="5"
            ></textarea>
        </div>

        <div class="learning-note">
            <h3>次に検証・学習したいこと</h3>
            <textarea 
                name="next_step" 
                placeholder="ここに「次に試してみたいこと」「もっと詳しく知りたいこと」を書きます。"
                rows="5"
            ></textarea>
        </div>

        <!-- 保存ボタン -->
        <button type="submit" class="save-button">学習メモを保存</button>
    </form>
    <!-- フォーム終了 -->

    <!-- 保存済みメモの表示エリア -->
    <div id="saved-memos" class="saved-memos-container">
        <h3>保存済みメモ</h3>
        <div id="memos-list"></div>
    </div>

</section>
```

### CSSの追加

```css
/* ===== 学習フォーム ===== */
.learning-form {
    background-color: #fff;
    padding: 30px;
    border-radius: 4px;
    margin-bottom: 40px;
}

.learning-form textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid #d4cfc5;
    border-radius: 4px;
    font-family: inherit;
    font-size: 0.95rem;
    line-height: 1.6;
    resize: vertical;
    margin-bottom: 15px;
}

.learning-form textarea:focus {
    outline: none;
    border-color: #8b6f47;
    box-shadow: 0 0 0 3px rgba(139, 111, 71, 0.1);
}

.save-button {
    background-color: #8b6f47;
    color: #fff;
    padding: 12px 30px;
    border: none;
    border-radius: 4px;
    font-size: 1rem;
    cursor: pointer;
    transition: background-color 0.3s ease;
}

.save-button:hover {
    background-color: #6b5535;
}

.save-button:active {
    transform: scale(0.98);
}

/* ===== 保存済みメモ表示 ===== */
.saved-memos-container {
    background-color: #fef9f5;
    padding: 30px;
    border-radius: 4px;
    border: 1px solid #e0dbd3;
}

.saved-memos-container h3 {
    font-size: 1.3rem;
    margin-bottom: 20px;
    color: #1a1a1a;
}

.memo-item {
    background-color: #fff;
    padding: 20px;
    margin-bottom: 20px;
    border-radius: 4px;
    border-left: 4px solid #d4a574;
}

.memo-item h4 {
    font-size: 1rem;
    font-weight: 600;
    margin-bottom: 10px;
    color: #1a1a1a;
}

.memo-item p {
    color: #555;
    line-height: 1.8;
    margin-bottom: 10px;
}

.memo-timestamp {
    font-size: 0.85rem;
    color: #999;
    font-style: italic;
}
```

---

## 【ステップ3】データベーススキーマを定義

### ファイル位置
`server/db/schema.ts`

### スキーマ定義コード

```typescript
import { sqliteTable, text, integer, timestamp } from 'drizzle-orm/sqlite-core';

// 学習メモテーブル
export const learningMemos = sqliteTable('learning_memos', {
    id: integer('id').primaryKey({ autoIncrement: true }),
    
    // 4つの学習項目
    understood: text('understood').notNull().default(''),        // 理解できたこと
    questions: text('questions').notNull().default(''),          // 疑問
    experience: text('experience').notNull().default(''),        // 体験との結びつき
    nextStep: text('next_step').notNull().default(''),           // 次のステップ
    
    // メタデータ
    createdAt: timestamp('created_at').notNull().defaultNow(),   // 作成日時
    updatedAt: timestamp('updated_at').notNull().defaultNow(),   // 更新日時
});

// TypeScript型定義
export type LearningMemo = typeof learningMemos.$inferSelect;
export type NewLearningMemo = typeof learningMemos.$inferInsert;
```

### マイグレーション実行

```bash
# データベーススキーマを作成
pnpm db:push
```

---

## 【ステップ4】バックエンドAPIエンドポイントを作成

### ファイル位置
`server/routes/learningMemo.ts`（新規作成）

### APIエンドポイントのコード

```typescript
import { Router } from 'express';
import { db } from '../db';
import { learningMemos } from '../db/schema';
import { eq } from 'drizzle-orm';

const router = Router();

/**
 * POST /api/learning-memo
 * 学習メモを保存する
 */
router.post('/learning-memo', async (req, res) => {
    try {
        const { understood, questions, experience, next_step } = req.body;

        // バリデーション（空文字列チェック）
        if (!understood && !questions && !experience && !next_step) {
            return res.status(400).json({
                success: false,
                message: '少なくとも1つのメモを入力してください'
            });
        }

        // データベースに保存
        const result = await db.insert(learningMemos).values({
            understood: understood || '',
            questions: questions || '',
            experience: experience || '',
            nextStep: next_step || '',
        }).returning();

        // 成功レスポンス
        res.json({
            success: true,
            message: '学習メモを保存しました',
            memo: result[0]
        });

    } catch (error) {
        console.error('Error saving learning memo:', error);
        res.status(500).json({
            success: false,
            message: 'メモの保存に失敗しました'
        });
    }
});

/**
 * GET /api/learning-memo
 * 保存済みメモ一覧を取得
 */
router.get('/learning-memo', async (req, res) => {
    try {
        const memos = await db
            .select()
            .from(learningMemos)
            .orderBy((table) => table.createdAt);

        res.json({
            success: true,
            memos: memos
        });

    } catch (error) {
        console.error('Error fetching learning memos:', error);
        res.status(500).json({
            success: false,
            message: 'メモの取得に失敗しました'
        });
    }
});

/**
 * DELETE /api/learning-memo/:id
 * 特定のメモを削除
 */
router.delete('/learning-memo/:id', async (req, res) => {
    try {
        const { id } = req.params;

        const result = await db
            .delete(learningMemos)
            .where(eq(learningMemos.id, parseInt(id)))
            .returning();

        if (result.length === 0) {
            return res.status(404).json({
                success: false,
                message: 'メモが見つかりません'
            });
        }

        res.json({
            success: true,
            message: 'メモを削除しました'
        });

    } catch (error) {
        console.error('Error deleting learning memo:', error);
        res.status(500).json({
            success: false,
            message: 'メモの削除に失敗しました'
        });
    }
});

export default router;
```

### サーバーメインファイルに統合

ファイル位置：`server/index.ts`

```typescript
import express from 'express';
import { createServer } from 'http';
import path from 'path';
import { fileURLToPath } from 'url';
import learningMemoRouter from './routes/learningMemo';  // 追加

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

async function startServer() {
    const app = express();
    const server = createServer(app);

    // ミドルウェア
    app.use(express.json());
    app.use(express.urlencoded({ extended: true }));

    // 静的ファイル
    const staticPath =
        process.env.NODE_ENV === 'production'
            ? path.resolve(__dirname, 'public')
            : path.resolve(__dirname, '..', 'dist', 'public');

    app.use(express.static(staticPath));

    // APIルート
    app.use('/api', learningMemoRouter);  // 追加

    // クライアント側ルーティング
    app.get('*', (_req, res) => {
        res.sendFile(path.join(staticPath, 'index.html'));
    });

    const port = process.env.PORT || 3000;

    server.listen(port, () => {
        console.log(`Server running on http://localhost:${port}/`);
    });
}

startServer().catch(console.error);
```

---

## 【ステップ5】フロントエンド側の処理（JavaScriptなし）

### フォーム送信時の処理

HTMLの`<form>`タグの`action`属性で、POSTリクエストを自動的にサーバーに送信します。

```html
<form method="POST" action="/api/learning-memo" class="learning-form">
    <!-- フォームフィールド -->
</form>
```

ブラウザが自動的に以下を実行します：
1. フォームデータを収集
2. `/api/learning-memo`にPOSTリクエストを送信
3. サーバーからのレスポンスを受け取る
4. ページをリロード

### 保存済みメモの表示（オプション：JavaScriptが必要）

より良いUXのために、JavaScriptで保存済みメモを非同期に表示することをお勧めします。

ファイル位置：`client/src/learning-memo.js`（新規作成）

```javascript
/**
 * 学習メモ機能のJavaScript
 * フォーム送信と保存済みメモ表示を処理
 */

// ページ読み込み時に保存済みメモを取得
document.addEventListener('DOMContentLoaded', async () => {
    await loadSavedMemos();
});

/**
 * 保存済みメモを取得して表示
 */
async function loadSavedMemos() {
    try {
        const response = await fetch('/api/learning-memo');
        const data = await response.json();

        if (!data.success) {
            console.error('Failed to load memos:', data.message);
            return;
        }

        const memosList = document.getElementById('memos-list');
        memosList.innerHTML = '';

        if (data.memos.length === 0) {
            memosList.innerHTML = '<p style="color: #999;">まだメモがありません</p>';
            return;
        }

        // メモを表示
        data.memos.forEach(memo => {
            const memoEl = createMemoElement(memo);
            memosList.appendChild(memoEl);
        });

    } catch (error) {
        console.error('Error loading memos:', error);
    }
}

/**
 * メモ要素を作成
 */
function createMemoElement(memo) {
    const div = document.createElement('div');
    div.className = 'memo-item';
    div.innerHTML = `
        <div style="display: flex; justify-content: space-between; align-items: start;">
            <div style="flex: 1;">
                ${memo.understood ? `<h4>✓ 理解できたこと</h4><p>${escapeHtml(memo.understood)}</p>` : ''}
                ${memo.questions ? `<h4>? 疑問</h4><p>${escapeHtml(memo.questions)}</p>` : ''}
                ${memo.experience ? `<h4>💡 体験との結びつき</h4><p>${escapeHtml(memo.experience)}</p>` : ''}
                ${memo.next_step ? `<h4>→ 次のステップ</h4><p>${escapeHtml(memo.next_step)}</p>` : ''}
                <p class="memo-timestamp">保存日時: ${new Date(memo.createdAt).toLocaleString('ja-JP')}</p>
            </div>
            <button onclick="deleteMemo(${memo.id})" style="background: #ccc; border: none; padding: 5px 10px; cursor: pointer; border-radius: 3px;">削除</button>
        </div>
    `;
    return div;
}

/**
 * メモを削除
 */
async function deleteMemo(id) {
    if (!confirm('このメモを削除しますか？')) {
        return;
    }

    try {
        const response = await fetch(`/api/learning-memo/${id}`, {
            method: 'DELETE'
        });
        const data = await response.json();

        if (data.success) {
            await loadSavedMemos();
        } else {
            alert('削除に失敗しました');
        }

    } catch (error) {
        console.error('Error deleting memo:', error);
        alert('削除に失敗しました');
    }
}

/**
 * HTMLエスケープ（XSS対策）
 */
function escapeHtml(text) {
    const map = {
        '&': '&amp;',
        '<': '&lt;',
        '>': '&gt;',
        '"': '&quot;',
        "'": '&#039;'
    };
    return text.replace(/[&<>"']/g, m => map[m]);
}
```

### index.htmlに追加

```html
<!-- </body>の直前に追加 -->
<script src="/learning-memo.js"></script>
```

---

## 【ステップ6】テストして動作確認

### 1. サーバーを起動

```bash
pnpm dev
```

### 2. ブラウザでアクセス

```
http://localhost:3000
```

### 3. 学習メモを入力して保存

- 学習メモセクションに移動
- 各テキストエリアに入力
- 「学習メモを保存」ボタンをクリック
- 保存済みメモが表示されることを確認

### 4. 動作確認項目

- [ ] フォーム送信でメモが保存される
- [ ] 保存済みメモが一覧表示される
- [ ] メモの削除機能が動作する
- [ ] ページをリロードしてもメモが残っている
- [ ] 複数のメモを保存できる

---

## 【トラブルシューティング】

### エラー：「Cannot find module 'drizzle-orm'」

**原因：** 依存パッケージがインストールされていない

**解決方法：**
```bash
pnpm install
```

### エラー：「POST /api/learning-memo 404」

**原因：** APIエンドポイントが登録されていない

**解決方法：**
1. `server/routes/learningMemo.ts`が存在することを確認
2. `server/index.ts`に`app.use('/api', learningMemoRouter);`が記載されていることを確認
3. サーバーを再起動

### エラー：「database is locked」

**原因：** データベースが複数のプロセスからアクセスされている

**解決方法：**
1. サーバーを停止
2. `server/db.sqlite`ファイルを削除
3. `pnpm db:push`を実行
4. サーバーを再起動

---

## 【セキュリティ対策】

### 実装済みの対策

1. **SQLインジェクション対策** - Drizzle ORMを使用（パラメータ化クエリ）
2. **XSS対策** - `escapeHtml()`関数でHTMLエスケープ
3. **入力検証** - 空文字列チェック

### 追加推奨対策

```typescript
// CSRF対策（オプション）
import csrf from 'csurf';
app.use(csrf());

// レート制限（オプション）
import rateLimit from 'express-rate-limit';
const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15分
    max: 100 // 最大100リクエスト
});
app.use('/api/', limiter);
```

---

## 【デプロイ時の注意】

### 本番環境での設定

```bash
# 環境変数を設定
export NODE_ENV=production
export DATABASE_URL=your-production-db-url

# ビルド
pnpm build

# サーバー起動
pnpm start
```

### データベースバックアップ

```bash
# SQLiteデータベースをバックアップ
cp server/db.sqlite server/db.sqlite.backup
```

---

## 【まとめ】

この実装により、以下が実現されます：

✅ HTMLフォームで学習メモを入力  
✅ サーバーがメモをデータベースに保存  
✅ 保存済みメモを一覧表示  
✅ メモを削除可能  
✅ ページをリロードしてもメモが残る  

次のステップ：
1. Manusで`webdev_add_feature "web-db-user"`を実行
2. このガイドに従ってコードを実装
3. テストして動作確認
4. 本番環境にデプロイ
