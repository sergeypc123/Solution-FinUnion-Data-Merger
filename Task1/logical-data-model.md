# Логическая модель данных

Модель общая для обоих банков: это то, к чему приводим данные FinUnion и RetailBank, а не схема какой-то одной системы. Исходник диаграммы — `diagrams/logical-data-model.md`.

Главные решения в модели:
- **Клиент получает единый ID** (`party_id`). Локальные ID из систем двух банков хранятся в отдельной таблице соответствий, а не в самом клиенте: у одного клиента их может быть несколько.
- **Счёт связан с клиентом через договор,** как в BIAN (Customer Agreement). Так проще описать счёт с несколькими владельцами и договор с несколькими счетами, а это одно из расхождений между двумя АБС.
- **Платёж и транзакция разделены:** платёж — распоряжение, транзакция — факт движения денег. Один платёж может дать несколько проводок (сумма + комиссия).
- **У любой записи есть «банк происхождения»** (`source_bank`: FU / RB). Это нужно в переходный период для сверок и отката.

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

## Ключевые связи

| Связь | Кардинальность | Что значит |
|---|---|---|
| Клиент → Договор | 1 : N | У клиента много договоров. Каждый договор принадлежит одному клиенту-заёмщику или владельцу. Созаёмщики и поручители — через «Связи клиентов» |
| Договор → Счёт | 1 : N | По одному договору может быть открыто несколько счетов (например, мультивалютный вклад) |
| Счёт → Карта | 1 : N | К одному счёту может быть выпущено несколько карт (основная и дополнительная) |
| Счёт / Карта → Транзакция | 1 : N | Все движения денег привязаны к счёту. Карточная операция дополнительно привязана к карте |
| Платёж → Транзакция | 1 : N | Один платёж исполняется одной или несколькими проводками (сумма, комиссия) |
| Заявка → Кредит | 1 : 0..1 | Одобренная и выданная заявка превращается в кредит |
| Кредит → Счёт | 1 : 1 | Кредит учитывается на ссудном счёте в АБС |
| Клиент → Обращение | 1 : N | Обращение можно привязать к договору, но это необязательно (консультация без продукта) |
| Клиент → Локальные ID | 1 : N | Один клиент — несколько записей в разных системах обоих банков. Это и есть результат дедупликации |
| Продукт → Тариф | 1 : N | Тарифы меняются со временем, история нужна для отчётности |

Модель логическая: физические таблицы в АБС двух банков устроены по-разному. Приведение к ней делается в слое интеграции и в DWH (Task2, Task3).
