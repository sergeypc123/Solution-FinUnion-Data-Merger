# logical-data-model

Источник: [`../logical-data-model.md`](../logical-data-model.md)

```mermaid
erDiagram
    PARTY ||--o{ PARTY_SOURCE_ID : "имеет локальные ID"
    PARTY ||--o{ CONTACT : "имеет"
    PARTY ||--o{ CONSENT : "даёт"
    PARTY ||--o{ PARTY_RELATIONSHIP : "участвует (сторона А)"
    PARTY ||--o{ PARTY_RELATIONSHIP : "участвует (сторона Б)"
    PARTY }o--|| SEGMENT : "относится к"
    PARTY }o--o| BRANCH : "обслуживается в"
    PARTY ||--o{ AGREEMENT : "заключает"
    PARTY ||--o{ LOAN_APPLICATION : "подаёт"
    PARTY ||--o{ CUSTOMER_CASE : "обращается"
    PRODUCT ||--o{ AGREEMENT : "оформляется по"
    PRODUCT ||--o{ TARIFF : "имеет"
    PRODUCT ||--o{ LOAN_APPLICATION : "запрашивается"
    BRANCH ||--o{ AGREEMENT : "оформил"
    AGREEMENT ||--o{ ACCOUNT : "открывает"
    AGREEMENT ||--o{ CARD : "выпускает"
    AGREEMENT ||--o| LOAN : "оформляет"
    LOAN_APPLICATION ||--o| LOAN : "становится"
    LOAN ||--|| ACCOUNT : "учитывается на ссудном"
    LOAN ||--o{ REPAYMENT_SCHEDULE : "имеет график"
    ACCOUNT ||--o{ CARD : "привязана"
    ACCOUNT ||--o{ TRANSACTION : "движение"
    CARD ||--o{ TRANSACTION : "операция по карте"
    PAYMENT ||--o{ TRANSACTION : "исполняется проводками"
    ACCOUNT ||--o{ PAYMENT : "списание с"
    CUSTOMER_CASE }o--o| AGREEMENT : "по договору"

    PARTY {
        uuid party_id PK "единый клиентский ID"
        string party_type "ФЛ / ИП / ЮЛ"
        string full_name
        date birth_date
        string inn
        string passport_hash "для сопоставления"
        string status
        string segment_code FK
        string source_bank "FU / RB / BOTH"
    }
    PARTY_SOURCE_ID {
        uuid party_id FK
        string system "FU_CRM, RB_CRM, FU_CORE ..."
        string local_id
        string match_rule "по какому правилу сопоставлен"
        decimal match_score
    }
    CONTACT {
        uuid contact_id PK
        uuid party_id FK
        string type "телефон / email / адрес"
        string value
        boolean is_primary
        boolean is_verified
        date valid_from
    }
    CONSENT {
        uuid consent_id PK
        uuid party_id FK
        string consent_type
        string status "дано / отозвано"
        date given_at
        date expires_at
    }
    PARTY_RELATIONSHIP {
        uuid party_a_id FK
        uuid party_b_id FK
        string relation_type
        decimal ownership_share
        date valid_from
        date valid_to
    }
    PRODUCT {
        string product_code PK
        string name
        string product_type
        string business_line
        string fu_code
        string rb_code
        string status
    }
    TARIFF {
        string tariff_code PK
        string product_code FK
        decimal rate
        decimal fee
        date valid_from
    }
    AGREEMENT {
        string agreement_id PK
        uuid party_id FK
        string product_code FK
        string branch_code FK
        string number
        date signed_at
        date end_date
        string status
        string source_bank
    }
    ACCOUNT {
        string account_number PK "20 знаков"
        string agreement_id FK
        string bic
        string currency
        string balance_account "балансовый счёт 2-го порядка"
        date opened_at
        date closed_at
        string status
    }
    CARD {
        string card_token PK
        string masked_pan
        string account_number FK
        string agreement_id FK
        string payment_system
        date expiry_date
        string status
    }
    LOAN {
        string loan_id PK
        string agreement_id FK
        string application_id FK
        decimal principal
        decimal rate
        int term_months
        decimal outstanding
        int overdue_days
    }
    REPAYMENT_SCHEDULE {
        string loan_id FK
        date due_date
        decimal principal_due
        decimal interest_due
        string status
    }
    LOAN_APPLICATION {
        string application_id PK
        uuid party_id FK
        string product_code FK
        decimal amount
        string channel
        string decision
        datetime decided_at
    }
    TRANSACTION {
        string transaction_id PK
        string account_number FK
        string card_token FK
        string payment_id FK
        datetime operation_at
        date posting_date
        decimal amount
        string currency
        string operation_type
        string mcc
        string channel
        string source_bank
    }
    PAYMENT {
        string payment_id PK
        string payer_account FK
        string beneficiary_account
        decimal amount
        string purpose
        string status
        datetime created_at
    }
    CUSTOMER_CASE {
        string case_id PK
        uuid party_id FK
        string agreement_id FK
        string channel
        string topic_code
        string status
        datetime opened_at
        datetime closed_at
    }
    BRANCH {
        string branch_code PK
        string bank
        string name
        string region
        string status
        string successor_code
    }
    SEGMENT {
        string segment_code PK
        string name
        string fu_code
        string rb_code
    }
```
