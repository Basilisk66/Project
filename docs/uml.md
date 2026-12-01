# UML-модель проекта «Obitel»

> Диаграммы описывают **целевую модель** системы. Часть сценариев уже реализована в MVP,
> часть запланирована. Соответствие требованиям приведено в конце документа.
>
> Нотация: акторы — фигуры с иконкой, варианты использования — овалы внутри границы системы,
> пунктирные стрелки — связи `include`/`extend`.

## 1. Общая контекстная диаграмма вариантов использования

```mermaid
flowchart LR
    Visitor(["Посетитель"])
    Client(["Клиент"])
    Agent(["Агент"])
    Manager(["Руководитель"])
    Admin(["Администратор"])
    SMTP(["SMTP-сервер"])
    DB[("PostgreSQL")]

    subgraph SYSTEM["Система «Obitel»"]
        UC1(["Просмотреть каталог"])
        UC2(["Открыть карточку объекта"])
        UC3(["Оставить заявку"])
        UC4(["Добавить объект"])
        UC5(["Опубликовать объект"])
        UC6(["Вести сделки"])
        UC7(["Смотреть отчёты"])
        UC8(["Управлять справочниками"])
        UC9(["Получать email-уведомления"])
    end

    Visitor --> UC1
    Visitor --> UC2
    Visitor --> UC3
    Client --> UC1
    Client --> UC3
    Agent --> UC4
    Agent --> UC5
    Agent --> UC6
    Manager --> UC7
    Admin --> UC8
    UC4 -.->|include| UC5
    UC3 -.->|include| UC9
    UC9 --- SMTP
    UC5 --- DB
    UC6 --- DB
```

**Пояснение.** Посетитель и клиент работают только с публичной частью. Агент добавляет
объекты и публикует их. Руководитель смотрит отчётность, администратор управляет
справочниками. PostgreSQL и SMTP — внешние участники.

## 2. Диаграмма вариантов использования: клиент

```mermaid
flowchart LR
    Client(["Клиент"])

    subgraph CLIENT["Клиентские сценарии"]
        UC10(["Просмотреть каталог"])
        UC11(["Отфильтровать объекты"])
        UC12(["Открыть карточку"])
        UC13(["Оставить заявку"])
        UC14(["Приложить фотографии"])
        UC15(["Получить подтверждение"])
    end

    Client --> UC10
    Client --> UC13
    UC10 --> UC11
    UC10 --> UC12
    UC13 --> UC14
    UC13 --> UC15
    UC14 -.->|extend| UC13
```

**Сценарий «Оставить заявку»:**

1. Клиент выбирает услугу: покупка, продажа, аренда или сдача.
2. Указывает имя, телефон, страну, город и параметры объекта.
3. При необходимости прикладывает фотографии.
4. Система проверяет данные и сохраняет заявку в `leads`.
5. Клиент получает подтверждение; сотруднику уходит письмо.

## 3. Диаграмма вариантов использования: сотрудник

```mermaid
flowchart LR
    Agent(["Агент"])

    subgraph STAFF["Рабочее место сотрудника"]
        UC20(["Войти в систему"])
        UC21(["Добавить объект"])
        UC22(["Загрузить фотографии"])
        UC23(["Проверить черновик"])
        UC24(["Опубликовать объект"])
        UC25(["Изменить статус объекта"])
        UC26(["Просмотреть заявки"])
    end

    Agent --> UC20
    Agent --> UC21
    Agent --> UC26
    UC20 --> UC21
    UC21 --> UC22
    UC21 --> UC23
    UC23 --> UC24
    UC24 --> UC25
    UC22 -.->|include| UC21
    UC24 -.->|include| UC25
```

**Сценарий «Добавить и опубликовать объект»:**

1. Сотрудник входит через `/login`.
2. Заполняет карточку объекта и загружает фотографии.
3. Объект сохраняется в статусе `Draft`.
4. На почту приходит ссылка с подписанным токеном.
5. Сотрудник открывает страницу подтверждения и нажимает «Опубликовать».
6. Объект переходит в `Active` и появляется в каталоге.

## 4. Диаграмма вариантов использования: руководитель и администратор

```mermaid
flowchart LR
    Manager(["Руководитель"])
    Admin(["Администратор"])

    subgraph ADMIN["Администрирование и отчётность"]
        UC30(["Управлять пользователями"])
        UC31(["Вести справочники"])
        UC32(["Формировать отчёты"])
        UC33(["Резервное копирование"])
        UC34(["Мониторинг доступности"])
        UC35(["Просматривать сделки"])
    end

    Admin --> UC30
    Admin --> UC31
    Admin --> UC33
    Admin --> UC34
    Manager --> UC32
    Manager --> UC35
    UC32 -.->|include| UC35
```

**Целевые сценарии.** Разграничение ролей, управление справочниками, отчёты и мониторинг
запланированы в дорожной карте. Сейчас реализован только вход сотрудника и резервное
копирование через скрипт.

## 5. Диаграмма состояний объекта недвижимости

```mermaid
stateDiagram-v2
    [*] --> Draft: Создание объекта
    Draft --> Active: Публикация по токену
    Active --> Reserved: Бронирование
    Reserved --> Sold: Сделка завершена
    Active --> Archived: Снятие с публикации
    Reserved --> Active: Отмена брони
    Sold --> [*]
    Archived --> [*]
```

**Текущая реализация:** поддержаны `Draft` и `Active`. Состояния `Reserved`, `Sold`,
`Archived` — целевые и требуют доработки схемы и интерфейса.

## 6. Диаграмма деятельности: обработка заявки

```mermaid
flowchart TD
    A(["Начало"]) --> B["Заполнение формы заявки"]
    B --> C{"Валидация полей"}
    C -- "Ошибка" --> D["Показать сообщение<br/>сохранить введённые данные"]
    D --> B
    C -- "Успех" --> E["Проверка и сохранение фотографий"]
    E --> F{"Формат и размер<br/>допустимы?"}
    F -- "Нет" --> G["Удалить временные файлы<br/>показать ошибку"]
    G --> B
    F -- "Да" --> H["INSERT leads"]
    H --> I{"Услуга — продажа<br/>или сдача объекта?"}
    I -- "Да" --> J["INSERT properties<br/>статус Draft"]
    I -- "Нет" --> K["Связать заявку<br/>с объектом и фото"]
    J --> K
    K --> L{"Ошибка БД?"}
    L -- "Да" --> M["ROLLBACK<br/>показать ошибку"]
    M --> N(["Конец"])
    L -- "Нет" --> O["COMMIT"]
    O --> P["Письмо сотруднику<br/>со ссылкой публикации"]
    P --> Q{"Письмо отправлено?"}
    Q -- "Да" --> R["Ответ: заявка принята"]
    Q -- "Нет" --> S["Ответ: заявка сохранена,<br/>письмо не отправлено"]
    R --> N
    S --> N
```

## 7. Концептуальная модель данных (ER)

```mermaid
erDiagram
    TYPEOFPROPERTY ||--o{ PROPERTIES : "тип объекта"
    OFFERTYPE ||--o{ PROPERTIES : "тип предложения"
    DEALSTATUS ||--o{ PROPERTIES : "статус"
    PROPERTIES ||--o{ PROPERTY_IMAGES : "фотографии"
    PROPERTIES ||--o{ DEALS : "объект сделки"
    PROPERTIES ||--o{ LEADS : "объект из заявки"
    CLIENTS ||--o{ DEALS : "продавец"
    CLIENTS ||--o{ DEALS : "покупатель"
    AGENTS ||--o{ DEALS : "агент"

    TYPEOFPROPERTY {
        int typeid PK
        varchar naming
    }
    OFFERTYPE {
        int offerid PK
        varchar offer
    }
    DEALSTATUS {
        int statusid PK
        varchar status
    }
    PROPERTIES {
        int propertyid PK
        int typeid FK
        varchar address
        varchar country
        varchar city
        int rooms
        numeric area
        int offerid FK
        int yearbuilt
        numeric price
        int statusid FK
        timestamptz created_at
        timestamptz updated_at
    }
    PROPERTY_IMAGES {
        int imageid PK
        int propertyid FK
        varchar imageurl
        boolean ismain
        int sortorder
    }
    CLIENTS {
        int clientid PK
        varchar clientname
        varchar phone
        varchar passportdata UK
        int type
    }
    AGENTS {
        int agentid PK
        varchar agentname UK
        numeric commissionpercent
    }
    DEALS {
        int dealid PK
        varchar dealnumber
        date dealdate
        int propertyid FK
        int sellerid FK
        int buyerid FK
        int agentid FK
        numeric saleprice
        numeric commission
        numeric dealcost
    }
    LEADS {
        int leadid PK
        varchar name
        varchar phone
        varchar service
        varchar country
        varchar city
        varchar property_type
        varchar offer_type
        varchar address
        int rooms
        numeric area
        int yearbuilt
        numeric price
        text message
        varchar status
        int propertyid FK
        timestamptz created_at
    }
```

**Комментарий.** Таблица `property_images` добавлена в веб-приложении и отсутствует в
исходном SQL-скрипте отчёта. Миграция `001_hardening.sql` добавила в `properties` поля
`country`, `city`, `created_at`, `updated_at`, а также отдельную таблицу `leads` для заявок.

## 8. Соответствие диаграмм требованиям

| Диаграмма | Требования | Статус |
|---|---|---|
| Контекстная | BR-01–BR-10 | Целевая модель |
| Клиент | FR-01–FR-14 | В основном реализовано |
| Сотрудник | FR-15–FR-21, FR-33, FR-34 | Реализованы вход, добавление и публикация |
| Руководитель и администратор | FR-22–FR-32, FR-35–FR-39 | Целевая модель |
| Состояния | FR-15–FR-19, BRL-01–BRL-03 | `Draft`/`Active` реализованы |
| Деятельность | FR-07–FR-14 | Реализовано |
| ER | BR-01, BR-05, BR-06 | Соответствует текущей схеме БД |
