# Аналитическая модель: операции по счетам и картам

## Область

Анализ операций клиентов объединённого банка: обороты по продуктам, каналам, регионам, сегментам и категориям покупок, сравнение клиентов FU и RB, активность клиентов после миграции. Это одна из главных управленческих витрин после слияния.

## Схема: «звезда»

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

Исходник: `diagrams/star-schema-transactions.md`.

## Факт

**`fact_transactions`** — одна строка на одну проведённую операцию (проводку по счёту или карточную операцию после клиринга). Авторизации без проведения и отменённые операции в этот факт не идут: они лежат в Lakehouse для антифрода.

Меры: сумма в валюте операции, сумма в рублях, комиссия, направление. Количество операций считается как `COUNT(*)`.

Рядом стоит второй факт — **`fact_account_balance_daily`** (снимок остатка по каждому счёту на конец дня). Он использует те же измерения: дата, клиент, счёт, продукт, отделение, валюта, банк. Это «согласованные измерения» (conformed dimensions): одни и те же таблицы измерений для разных фактов, поэтому обороты и остатки сравниваются в одном отчёте без расхождений.

## Измерения

| Измерение | Что даёт | Особенности |
|---|---|---|
| `dim_date` | Анализ по дням, месяцам, кварталам, рабочим дням | Генерируется заранее на годы вперёд |
| `dim_customer` | Сегмент, регион, тип клиента, возрастная группа | **SCD2:** если клиент перешёл в другой сегмент, старые операции остаются в старом сегменте. Без ПДн: ФИО и документов здесь нет, только `party_id` |
| `dim_account` | Тип и статус счёта | Номер счёта маскирован |
| `dim_card` | Платёжная система, тип карты | Только токен, без PAN |
| `dim_product` | Продукт по **целевому каталогу FU** | Хранит и старый код RB: можно сравнить «как было» и «как стало» |
| `dim_branch` | Город, регион, макрорегион | Закрытые офисы мапятся на преемника |
| `dim_channel` | Канал операции | Единый справочник для обоих банков |
| `dim_operation_type` | Тип и группа операции | Через маппинг FU ↔ RB из MDM |
| `dim_merchant_category` | Категория покупок по MCC | Только для карточных операций |
| `dim_currency` | Валюта операции | — |
| `dim_source_bank` | FinUnion или RetailBank, система-источник | Нужно в переходный период: сверки, сравнение клиентов двух банков, контроль миграции |

## Почему «звезда», а не «снежинка»

- **Меньше JOIN-ов.** У каждого измерения один JOIN к факту. В «снежинке» регион вынесен бы из отделения, группа операции — из типа операции, и каждый отчёт тянул бы цепочку JOIN-ов. Для OLAP, где запросы агрегируют миллионы строк, это заметно медленнее.
- **Проще для BI и бизнеса.** Аналитик и BI-инструмент видят понятную картину: «вот операции, вот по чему их можно резать». Измерения маленькие, денормализация в них почти ничего не стоит.
- **Хорошо ложится на MPP и колоночное хранение.** В Greenplum факт распределяется по сегментам по `account_key` и партиционируется по месяцу. Маленькие измерения реплицируются на все сегменты, и JOIN выполняется локально, без пересылки данных.
- **Иерархии сохраняются внутри измерения:** город → регион → макрорегион в `dim_branch`, операция → группа в `dim_operation_type`. Drill-down работает и без «снежинки».

Где «снежинка» была бы оправдана: если бы измерение было огромным и часто менялось частично (например, полный граф продуктовых иерархий). Здесь не тот случай.

## Как модель отвечает на вопросы бизнеса

- Обороты и число операций по продуктам, каналам, регионам за период, отдельно по клиентам FU и RB.
- Как изменилась активность клиентов RB после перехода на продукты FU (`dim_customer.origin_bank` + `dim_product.legacy_rb_code`).
- Структура трат по категориям MCC по сегментам.
- Доход от комиссий по продуктам и отделениям.
