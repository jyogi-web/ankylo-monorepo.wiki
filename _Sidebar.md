```mermaid
erDiagram
    %% ユーザー関連
    Users ||--o{ Profiles : has
    Users ||--o{ Decks : owns
    Users ||--o{ Qualifications : holds
    Users ||--o{ Gacha : performs
    Users ||--o{ SessionCache : has
    Users ||--o{ RoomParticipants : joins
    Users ||--o{ Matches : "participates in"

    %% プロフィール
    Profiles }o--|| Users : belongs_to

    %% デッキとカード
    Decks }o--|| Users : belongs_to
    Decks ||--o{ DeckCards : contains
    DeckCards }o--|| Decks : belongs_to
    DeckCards }o--|| Cards : includes
    Cards ||--o{ DeckCards : included_in
    Cards }o--|| Types : has_type

    %% ガチャ
    Gacha }o--|| Users : belongs_to
    Gacha }o--|| Cards : rewards

    %% 資格
    Qualifications }o--|| Users : belongs_to

    %% 対戦関連
    Matches }o--|| Rooms : occurs_in
    Matches }o--|| Users : player1
    Matches }o--|| Users : player2

    %% ルームと参加者
    Rooms ||--o{ RoomParticipants : has
    RoomParticipants }o--|| Rooms : belongs_to
    RoomParticipants }o--|| Users : joins

    %% タイプと相性
    Types ||--o{ Cards : classifies
    Types ||--o{ TypeCompatibility : has
    TypeCompatibility }o--|| Types : type
    TypeCompatibility }o--|| Types : against_type

    %% セッションキャッシュ
    SessionCache }o--|| Users : belongs_to

```