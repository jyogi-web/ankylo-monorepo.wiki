1. users
- ユーザー情報
2. room
- ゲームルームの情報
3. room_members
- ルームへの参加状況
4. matches
- 対戦情報
5. decks
- デッキの種類
6. deck_cards
- デッキの5枚何にするか
7. cards
- 資格の全部
8. user_cards
- ユーザーが取得したカードの情報

USERS ||--o{ ROOMS : "作成する"
USERS ||--o{ ROOM_MEMBERS : "参加する"
ROOMS ||--o{ ROOM_MEMBERS : "含む"
ROOMS ||--o{ MATCHES : "含む"
USERS ||--o{ MATCHES : "プレイヤーとして参加"
DECKS ||--o{ MATCHES : "使用される"
DECKS ||--o{ DECK_CARDS : "含む"
CARDS ||--o{ DECK_CARDS : "含まれる"
USER||--o{ USER_CARDS : ""