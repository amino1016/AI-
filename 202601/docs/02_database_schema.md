# データベース設計 (MySQL)

## 1. テーブル一覧

### 1.1 `knowledges` (ナレッジ管理)
| カラム名 | 型 | 説明 |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED | プライマリキー |
| `dify_document_id` | VARCHAR(255) | Dify側のドキュメントID (同期用) |
| `title` | VARCHAR(255) | 質問ワード/タイトル |
| `content` | TEXT | 詳細内容（RAG参照用） |
| `category_id` | INT | カテゴリID |
| `department` | VARCHAR(100) | 部署・適用範囲 (metadata用) |
| `status` | ENUM | draft, reviewing, published, archived |
| `revision_num` | INT | 版数 (1.0, 1.1等) |
| `revised_at` | DATE | 改定日 |
| `created_at` | TIMESTAMP | 作成日時 |
| `updated_at` | TIMESTAMP | 最終更新日時 |

### 1.2 `categories` (カテゴリ管理)
| カラム名 | 型 | 説明 |
| :--- | :--- | :--- |
| `id` | INT UNSIGNED | プライマリキー |
| `name` | VARCHAR(100) | カテゴリ名 (例: 総務, ITヘルプ) |
| `description` | TEXT | 説明 |

### 1.3 `conversation_logs` (対話履歴)
| カラム名 | 型 | 説明 |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED | プライマリキー |
| `session_id` | VARCHAR(100) | セッション識別子 |
| `user_query` | TEXT | ユーザーの質問 |
| `ai_response` | TEXT | AIの回答 |
| `source_nodes` | JSON | 参照ドキュメントの情報 |
| `is_resolved` | BOOLEAN | 一次解決フラグ |
| `created_at` | TIMESTAMP | 発生日時 |

### 1.4 `users` (管理者・編集者)
| カラム名 | 型 | 説明 |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED | プライマリキー |
| `name` | VARCHAR(255) | 指名 |
| `email` | VARCHAR(255) | メールアドレス (ログイン用) |
| `password` | VARCHAR(255) | ハッシュ済みパスワード |
| `role` | ENUM | admin, editor, viewer |

## 2. リレーションシップ
- `knowledges.category_id` -> `categories.id`
- `knowledges` のメタデータやログはDify側のナレッジIDと間接的に紐づけ可能な設計とする。
