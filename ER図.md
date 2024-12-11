```mermaid
erDiagram
    %% ユーザー関連
    Users ||--o{ Rooms : 作成する
    Users ||--o{ RoomMembers : 参加する
    Users ||--o{ Matches : "参加する"
    Users ||--o{ AuthTokens : 所有する

    %% ルーム関連
    Rooms ||--o{ RoomMembers : 含む
    Rooms ||--o{ Matches : 含む

    %% マッチ関連
    Matches ||--|| Decks : 使用する
    Matches ||--|| Users : プレイヤー1として
    Matches ||--|| Users : プレイヤー2として

    %% デッキ関連
    Decks ||--o{ DeckCards : 含む
    DeckCards ||--|| Decks : 所属する
    DeckCards ||--|| Cards : 含む

    %% カード関連
    Cards ||--o{ DeckCards : 含まれる

    %% 認証トークン関連
    AuthTokens ||--|| Users : 所有する
`