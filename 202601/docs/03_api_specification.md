# API仕様・AI連携設計

## 1. 内部API（Laravel ⇔ Dify/LM Studio）

### 1.1 質問送信 (Proxy)
- **Endpoint**: `POST /api/chat/ask`
- **Request**: `{ "query": "string" }`
- **Response**: `{ "answer": "string", "sources": [ { "title": "string", "url": "string" } ] }`
- **内部処理**: Dify APIをコール。Dify未設定時は **AI Mock 処理** を実行。

### 1.2 ナレッジ同期
- **Endpoint**: `POST /api/knowledge/sync`
- **内容**: 管理画面で更新されたナレッジを Dify のナレッジベースに反映する同期バッチ。

## 2. AI Mock 戦略 (POC最小実装)

AIやDifyが導入されていない環境でもフロントエンド開発が可能なよう、以下のモック機能を実装する。

### 2.1 キーワードマッチング・モック
Dify API通信エラーや設定オフの際に機能する。
1. `knowledges` テーブルから `title` で部分一致検索を行う。
2. 一致するものがあれば、その `content` を「AIの回答のふり」をして返却する。
3. 一致がなければ「申し訳ありません、その質問にはお答えできません」という固定メッセージを返す。

## 3. 外部連携（Dify API）

- **Base URL**: `http://dify-api:5001/v1`
- **Auth**: Bearer Token
- **API型**: Chat-App
- **ストリーミング**: 初期POCでは非推奨（実装簡略化のため）。一括取得で実装。

## 4. セキュリティ対策
- **レート制限**: 1IPあたり1分間10件まで（DoS対策）。
- **入力バリデーション**: 1000文字以上の入力制限。
