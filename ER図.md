```mermaid
erDiagram
    USERS {
        INT id PK "ユーザーの一意識別子"
        VARCHAR username "ユーザー名"
        VARCHAR email "メールアドレス"
        VARCHAR password_hash "パスワードのハッシュ"
        DATETIME created_at "アカウント作成日時"
        DATETIME updated_at "アカウント更新日時"
    }

    ROOMS {
        INT id PK "ルームの一意識別子"
        VARCHAR name "ルーム名"
        INT created_by FK "ルーム作成者のユーザーID"
        ENUM status "ルームの状態"
        DATETIME created_at "ルーム作成日時"
        DATETIME updated_at "ルーム更新日時"
    }

    ROOM_MEMBERS {
        INT id PK "メンバーの一意識別子"
        INT room_id FK "ルームID"
        INT user_id FK "ユーザーID"
        DATETIME joined_at "参加日時"
    }

    MATCHES {
        INT id PK "マッチの一意識別子"
        INT room_id FK "ルームID"
        INT player1_id FK "プレイヤー1のユーザーID"
        INT player2_id FK "プレイヤー2のユーザーID"
        INT deck_id FK "使用するデッキID"
        DATETIME start_time "マッチ開始時間"
        DATETIME end_time "マッチ終了時間"
        ENUM result "マッチ結果"
    }

    DECKS {
        INT id PK "デッキの一意識別子"
        VARCHAR name "デッキ名"
        TEXT description "デッキの説明"
        DATETIME created_at "デッキ作成日時"
        DATETIME updated_at "デッキ更新日時"
    }

    DECK_CARDS {
        INT deck_id PK FK "デッキID"
        INT card_id PK FK "カードID"
        INT quantity "カードの枚数"
    }

    CARDS {
        INT id PK "カードの一意識別子"
        VARCHAR name "カード名"
        TEXT description "カードの説明"
        VARCHAR type "カードの種類"
        INT power "カードの強さや能力値"
        DATETIME created_at "カード作成日時"
        DATETIME updated_at "カード更新日時"
    }

    AUTH_TOKENS {
        INT id PK "トークンの一意識別子"
        INT user_id FK "ユーザーID"
        VARCHAR token "認証トークン"
        DATETIME expires_at "トークンの有効期限"
        DATETIME created_at "トークン作成日時"
    }

    %% 関係性の定義
    USERS ||--o{ ROOMS : "作成する"
    USERS ||--o{ ROOM_MEMBERS : "参加する"
    ROOMS ||--o{ ROOM_MEMBERS : "含む"
    ROOMS ||--o{ MATCHES : "含む"
    USERS ||--o{ MATCHES : "プレイヤーとして参加"
    DECKS ||--o{ MATCHES : "使用される"
    DECKS ||--o{ DECK_CARDS : "含む"
    CARDS ||--o{ DECK_CARDS : "含まれる"
    USERS ||--o{ AUTH_TOKENS : "所有する"

```