# migration-roadmap

Источник: [`../migration-plan.md`](../migration-plan.md)

```mermaid
gantt
    title План миграции FinUnion + RetailBank (12 месяцев)
    dateFormat YYYY-MM-DD
    axisFormat %m.%y
    section Основа
    1. Data discovery и мобилизация          :s1, 2027-01-01, 30d
    2. MDM и единый клиентский ID            :s2, 2027-01-15, 75d
    3. Единая управленческая отчётность      :s3, 2027-02-01, 58d
    Контрольная точка 3 месяца               :milestone, m1, 2027-03-31, 0d
    section Платформа
    4. Lakehouse и MPP DWH                   :s4, 2027-04-01, 120d
    6. Регуляторная отчётность на целевом DWH :s6, 2027-06-01, 120d
    section Миграция
    5. Клиенты и CRM (cutover)               :s5, 2027-05-01, 120d
    7а. Кредиты RB → FU Loans                :s7a, 2027-07-01, 90d
    7б. Счета и карты RB волнами             :s7b, 2027-08-01, 150d
    section Вывод legacy
    8. Архивирование и вывод систем RB       :s8, 2027-09-01, 122d
    Целевое состояние                        :milestone, m2, 2027-12-31, 0d
```
