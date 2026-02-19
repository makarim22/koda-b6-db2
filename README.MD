``` mermaid
erDiagram
     USER ||--o{ ACCOUNT : "has"
    ACCOUNT ||--o{ TRANSACTION : "initiates/receives"
    USER ||--o{ PAYMENT_METHOD : "registers"
    TRANSACTION ||--o| MERCHANT : "to/from"
    PAYMENT_METHOD ||--o{ TRANSACTION : "used_for"
 

USER {
    int id PK
    string name
    string email
    string phone_number
    dateTime createdAt
}

ACCOUNT {
  int id PK
  int user_id FK
  string name
  decimal balance
  dateTime createdAt
  string currency
  enum status

}

MERCHANT {
    int id PK
    string name
    string address
    string industry
    string type

}

TRANSACTION {
 int id PK
 int sender_id FK
 int receiver_id FK
 int merchant_id FK
 int amout
 string type
 enum status
 decimal amount
 Timestamp transaction_time
}

PAYMENT_METHOD {
 id payment_method PK
 string name
 string type
 string provider
 int user_id FK
}
```