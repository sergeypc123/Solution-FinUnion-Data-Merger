# target-data-architecture

Источник: [`../target-data-architecture.md`](../target-data-architecture.md)

```mermaid
flowchart LR
    subgraph OPS["Операционный контур (OLTP)"]
        direction TB
        channels["Каналы: мобильное и веб-приложения,<br/>офисы, контакт-центр"]
        crm["FU CRM<br/>(единая CRM)"]
        core["FU Core<br/>(целевая АБС)"]
        cards["FU Cards<br/>(процессинг)"]
        loans["FU Loans<br/>(кредитная система)"]
        rbleg["Системы RB<br/>в выводе: Core, Cards<br/>(до конца миграции)"]
    end

    subgraph MDMZ["MDM"]
        direction TB
        cust["Customer Hub<br/>золотая запись, единый ID,<br/>контакты, согласия, связи"]
        ref["Reference Data<br/>продукты, отделения,<br/>сегменты, НСИ"]
    end

    subgraph INT["Integration Layer"]
        direction TB
        esb["ESB / API Gateway<br/>синхронный обмен"]
        kafka["Kafka + Schema Registry<br/>события"]
        cdc["CDC (Debezium)"]
    end

    subgraph PLAT["Аналитическая платформа"]
        direction TB
        subgraph LH["Data Lakehouse"]
            s3[("Объектное хранилище S3<br/>(Ceph / MinIO)")]
            iceberg["Apache Iceberg<br/>raw → cleansed → curated"]
            trino["Trino (SQL)"]
            spark["Spark (тяжёлая обработка)"]
        end
        subgraph DW["DWH"]
            dwh[("MPP DWH на базе PostgreSQL<br/>(Greenplum / Arenadata DB)<br/>stage → core → marts")]
        end
        airflow["Airflow<br/>оркестрация"]
        dbt["dbt + тесты качества"]
    end

    subgraph CONS["Потребители"]
        direction TB
        bi["Единая BI"]
        risk["Риск и антифрод"]
        ds["Аналитики, data science"]
        reg(["🏛 Регулятор"])
        graphdb["Графовая БД<br/>связи клиентов"]
        search["OpenSearch<br/>поиск по обращениям"]
    end

    datahub["DataHub<br/>каталог, lineage, владельцы,<br/>бизнес-глоссарий (BIAN)"]

    channels --> crm & core & cards & loans
    crm <-->|"клиенты: ввод и единый ID"| cust
    core & cards & loans -->|"ссылки на клиентов"| cust
    ref -->|"справочники"| esb
    esb <--> crm & core & cards & loans
    core & cards & loans & crm --> cdc
    cdc --> kafka
    cust -->|"события клиента"| kafka
    rbleg -.->|"выгрузки до вывода, архив"| s3

    kafka -->|"стриминг событий и CDC"| iceberg
    iceberg --- s3
    trino --- iceberg
    spark --- iceberg
    iceberg -->|"curated-данные для отчётности"| dwh
    cust & ref -->|"измерения"| dwh
    airflow -.->|"запускает"| spark & dbt
    dbt -.->|"модели"| dwh & trino

    dwh -->|"витрины"| bi
    dwh -->|"регуляторные формы"| reg
    trino --> risk & ds
    kafka -->|"онлайн-события"| risk
    cust --> graphdb
    crm --> search

    PLAT -.->|"метаданные, lineage"| datahub
    INT -.-> datahub
    MDMZ -.-> datahub
```
