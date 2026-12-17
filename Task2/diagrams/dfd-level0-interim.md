# dfd-level0-interim

Источник: [`../data-flows.md`](../data-flows.md)

```mermaid
flowchart LR
    %% Внешние сущности
    client(["👤 Клиент"])
    staff(["👤 Сотрудник банка"])
    regulator(["🏛 Регулятор (ЦБ)"])
    analyst(["👤 Аналитик / руководство"])

    subgraph FU["FinUnion"]
        fucrm["FU CRM"]
        fucore["FU Core Banking"]
        fucards["FU Card Processing"]
        fuloans["FU Loan System"]
        fudwh[("FU DWH<br/>регуляторка FU")]
    end

    subgraph RB["RetailBank"]
        rbcrm["RB CRM"]
        rbcore["RB Core Banking"]
        rbcards["RB Card Processing"]
        rbloans["RB Loan System"]
        rbdwh[("RB DWH<br/>регуляторка RB")]
    end

    subgraph NEW["Новые компоненты (3 месяца)"]
        il{{"Integration Layer<br/>FU ESB + Kafka + CDC"}}
        subgraph MDMB["MDM Customer Hub"]
            p1(("P1. Проверка и<br/>нормализация"))
            p2(("P2. Сопоставление<br/>и золотая запись"))
            mdmstore[("Золотые записи,<br/>справочники, маппинг")]
        end
        subgraph DWHB["Единый DWH (PostgreSQL)"]
            p3(("P3. Очистка,<br/>обогащение party_id"))
            p4(("P4. Расчёт<br/>витрин"))
            dwhstore[("Слои: stage → core → marts")]
        end
        bi["Единая BI"]
        datahub["DataHub<br/>каталог и lineage"]
    end

    client -->|"C/U заявки, контакты"| fucrm
    client -->|"C/U заявки, контакты"| rbcrm
    staff -->|"C/U клиенты, обращения"| fucrm
    staff -->|"C/U клиенты, обращения"| rbcrm

    fucrm -->|"C/U клиенты, контакты (события)"| il
    rbcrm -->|"C/U клиенты, контакты (CDC)"| il
    fucore -.->|"R владельцы счетов, договоры"| il
    rbcore -.->|"R владельцы счетов, договоры"| il
    fuloans -.->|"R заёмщики, поручители"| il
    rbloans -.->|"R заёмщики, поручители"| il

    il -->|"C/U сырые записи"| p1
    p1 -->|"V формат, документы, ИНН"| p2
    p2 -->|"C/U золотая запись, D-merge дублей"| mdmstore
    mdmstore -->|"E единый ID клиента"| il
    il -->|"U единый ID, R профиль"| fucrm
    il -->|"U единый ID"| rbcrm
    il -->|"C клиент RB при покупке продукта FU"| fucore
    il -->|"R продукты клиента RB<br/>(временный поток)"| fucrm

    fucore -->|"R счета, остатки, проводки (CDC)"| il
    rbcore -.->|"R счета, остатки, проводки (выгрузка)"| il
    fucards -.->|"R карты, операции"| il
    rbcards -.->|"R карты, операции"| il
    il -.->|"R сырые данные в stage"| p3
    mdmstore -.->|"E клиенты, справочники, маппинг кодов"| p3
    p3 -->|"V, E"| dwhstore
    dwhstore --> p4
    p4 -->|"A управленческие витрины"| bi
    bi -->|"R дашборды"| analyst

    fucore -.->|"R"| fudwh
    rbcore -.->|"R"| rbdwh
    fudwh -.->|"A регуляторные формы FU"| regulator
    rbdwh -.->|"A регуляторные формы RB"| regulator
    fudwh -.->|"R сверка показателей"| p3
    rbdwh -.->|"R сверка показателей"| p3

    il -.->|"R метаданные, схемы"| datahub
    dwhstore -.->|"R lineage, владельцы"| datahub
    mdmstore -.->|"R метаданные справочников"| datahub
```
