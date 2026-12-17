# star-schema-transactions

Источник: [`../analytical-model.md`](../analytical-model.md)

```mermaid
erDiagram
    fact_transactions }o--|| dim_date : "дата операции"
    fact_transactions }o--|| dim_customer : "клиент"
    fact_transactions }o--|| dim_account : "счёт"
    fact_transactions }o--o| dim_card : "карта"
    fact_transactions }o--|| dim_product : "продукт"
    fact_transactions }o--|| dim_branch : "отделение"
    fact_transactions }o--|| dim_channel : "канал"
    fact_transactions }o--|| dim_operation_type : "тип операции"
    fact_transactions }o--o| dim_merchant_category : "MCC"
    fact_transactions }o--|| dim_currency : "валюта"
    fact_transactions }o--|| dim_source_bank : "банк происхождения"

    fact_transactions {
        bigint transaction_key PK
        string transaction_id "из источника"
        int date_key FK
        bigint customer_key FK
        bigint account_key FK
        bigint card_key FK
        int product_key FK
        int branch_key FK
        int channel_key FK
        int operation_type_key FK
        int mcc_key FK
        int currency_key FK
        int source_bank_key FK
        decimal amount_original "в валюте операции"
        decimal amount_rub "в рублях по курсу ЦБ"
        decimal fee_rub "комиссия"
        smallint direction "1 приход, -1 расход"
        timestamp operation_ts "с часовым поясом"
    }
    dim_date {
        int date_key PK
        date full_date
        int year
        int quarter
        int month
        int week
        boolean is_workday
    }
    dim_customer {
        bigint customer_key PK
        uuid party_id "единый ID из MDM"
        string party_type
        string segment
        string region
        string age_group
        string origin_bank "FU / RB / BOTH"
        date valid_from "SCD2"
        date valid_to "SCD2"
        boolean is_current
    }
    dim_account {
        bigint account_key PK
        string account_number_masked
        string account_type
        string balance_account
        date opened_at
        string status
    }
    dim_card {
        bigint card_key PK
        string card_token
        string payment_system
        string card_type
        string status
    }
    dim_product {
        int product_key PK
        string product_code "целевой код FU"
        string product_name
        string product_type
        string business_line
        string legacy_rb_code
    }
    dim_branch {
        int branch_key PK
        string branch_code
        string city
        string region
        string macro_region
    }
    dim_channel {
        int channel_key PK
        string channel "мобильное, веб, офис, банкомат, POS"
    }
    dim_operation_type {
        int operation_type_key PK
        string code
        string name
        string group_name
    }
    dim_merchant_category {
        int mcc_key PK
        string mcc
        string category
    }
    dim_currency {
        int currency_key PK
        string iso_code
        string name
    }
    dim_source_bank {
        int source_bank_key PK
        string bank "FinUnion / RetailBank"
        string source_system
    }
```
