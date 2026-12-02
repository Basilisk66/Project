# UML-модель информационной системы «Obitel»

> **Документ:** графические модели системы.
> **Нотация:** UML 2.x, адаптированная для Mermaid.
> **Связанные документы:** [01-analysis.md](01-analysis.md), [02-design.md](02-design.md).

Диаграммы описывают систему с двух сторон: **поведение** (что делают пользователи и как
система реагирует) и **структуру** (из каких компонентов, классов и таблиц состоит решение).
Часть состояний и ролей относится к целевой модели и отмечена в пояснениях.

## 1. Диаграмма вариантов использования

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'lineColor': '#64748b', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart LR
    Visitor(["Посетитель"]):::actor
    Client(["Клиент"]):::actor
    Agent(["Сотрудник"]):::actor
    Manager(["Руководитель"]):::actor

    subgraph SYSTEM["ИС «Obitel»"]
        direction TB
        UC1(["Просмотреть каталог"])
        UC2(["Открыть карточку объекта"])
        UC3(["Оставить заявку"])
        UC4(["Войти в систему"])
        UC5(["Добавить объект"])
        UC6(["Опубликовать объект"])
        UC7(["Просмотреть отчётность"])
        UC8(["Управлять справочниками"])
    end

    Visitor --> UC1
    Visitor --> UC2
    Client --> UC1
    Client --> UC3
    Agent --> UC4
    UC4 --> UC5
    UC5 --> UC6
    Manager --> UC7
    Manager --> UC8

    classDef actor fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a,font-weight:bold
    classDef usecase fill:#ffffff,stroke:#6366f1,stroke-width:1.5px,color:#1e1b4b
    class UC1,UC2,UC3,UC4,UC5,UC6,UC7,UC8 usecase
    style SYSTEM fill:#f8fafc,stroke:#6366f1,stroke-width:2px,color:#312e81
```

**Пояснение.** Посетитель и клиент работают только с публичной частью: каталогом, карточкой
и заявкой. Сотрудник добавляет объекты и публикует их. Руководитель смотрит отчётность и
управляет справочниками. Заявка использует каталог как источник выбора объекта, поэтому
этот сценарий показан отдельной связью актора с системой.

## 2. Детализация: рабочее место сотрудника

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'lineColor': '#64748b', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart LR
    Agent(["Сотрудник"]):::actor

    subgraph WORKSPACE["Рабочее место сотрудника"]
        direction TB
        UC10(["Войти в систему"])
        UC11(["Добавить объект"])
        UC12(["Загрузить фотографии"])
        UC13(["Проверить черновик"])
        UC14(["Опубликовать объект"])
        UC15(["Снять с публикации"])
        UC16(["Просмотреть заявки"])
    end

    Agent --> UC10
    Agent --> UC16
    UC10 --> UC11
    UC11 --> UC12
    UC11 --> UC13
    UC13 --> UC14
    UC14 --> UC15
    UC11 -.->|include| UC12
    UC14 -.->|include| UC13

    classDef actor fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a,font-weight:bold
    classDef usecase fill:#ffffff,stroke:#6366f1,stroke-width:1.5px,color:#1e1b4b
    class UC10,UC11,UC12,UC13,UC14,UC15,UC16 usecase
    style WORKSPACE fill:#f8fafc,stroke:#6366f1,stroke-width:2px,color:#312e81
```

**Пояснение.** Основной сценарий сотрудника: вход → создание объекта → загрузка фотографий →
проверка черновика → публикация. Снятие с публикации относится к целевому состоянию.

## 3. Диаграмма деятельности: обработка заявки

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart TD
    Start(["Начало"]):::start
    Form["Заполнение формы заявки"]:::action
    Check{"CSRF, honeypot<br/>и поля корректны?"}:::decision
    Error["Показать ошибку<br/>сохранить введённые данные"]:::error
    Files["Проверка фотографий<br/>Pillow, размер, формат"]:::action
    FilesOk{"Файлы корректны?"}:::decision
    Clean["Удалить временные файлы"]:::error
    Lead["INSERT INTO leads"]:::action
    NeedProperty{"Услуга — продажа<br/>или сдача объекта?"}:::decision
    Draft["INSERT INTO properties<br/>статус Draft"]:::action
    Link["Связать заявку<br/>с объектом и фото"]:::action
    DbOk{"Ошибка базы данных?"}:::decision
    Rollback["ROLLBACK<br/>удалить файлы"]:::error
    Commit["COMMIT"]:::action
    Queue["Поставить письмо<br/>в фоновую очередь"]:::action
    MailOk{"Письмо отправлено?"}:::decision
    Success["Ответ: заявка принята"]:::success
    Partial["Ответ: заявка сохранена,<br/>письмо не отправлено"]:::warning
    Finish(["Конец"]):::finish

    Start --> Form --> Check
    Check -- "Нет" --> Error --> Form
    Check -- "Да" --> Files --> FilesOk
    FilesOk -- "Нет" --> Clean --> Error
    FilesOk -- "Да" --> Lead --> NeedProperty
    NeedProperty -- "Да" --> Draft --> Link
    NeedProperty -- "Нет" --> Link
    Link --> DbOk
    DbOk -- "Да" --> Rollback --> Finish
    DbOk -- "Нет" --> Commit --> Queue --> MailOk
    MailOk -- "Да" --> Success --> Finish
    MailOk -- "Нет" --> Partial --> Finish

    classDef start fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef finish fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef action fill:#eef2ff,stroke:#6366f1,stroke-width:1.5px,color:#1e1b4b
    classDef decision fill:#fef9c3,stroke:#ca8a04,stroke-width:1.5px,color:#713f12
    classDef error fill:#fee2e2,stroke:#dc2626,stroke-width:1.5px,color:#7f1d1d
    classDef success fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
    classDef warning fill:#ffedd5,stroke:#ea580c,stroke-width:1.5px,color:#7c2d12
```

**Пояснение.** Диаграмма показывает полный путь заявки: валидация, проверка файлов,
сохранение в `leads`, создание черновика для продажи или сдачи, фиксация транзакции и
фоновая отправка письма. Ошибка email не отменяет сохранение заявки.

## 4. Диаграмма последовательности: публикация объекта

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'lineColor': '#475569', 'actorBkg': '#dbeafe', 'actorBorder': '#1d4ed8'}}}%%
sequenceDiagram
    autonumber
    actor A as Сотрудник
    participant W as Flask-приложение
    participant DB as PostgreSQL
    participant Q as Очередь писем
    participant M as SMTP-сервер

    A->>W: POST /add-property<br/>данные и фотографии
    W->>W: Валидация, Pillow, UUID
    W->>DB: INSERT properties (Draft)
    W->>DB: INSERT property_images
    W->>DB: INSERT leads
    W->>Q: Поставить письмо в очередь
    Q-->>M: Отправить ссылку публикации
    M-->>A: Письмо со ссылкой
    A->>W: GET /publish-property/id/token
    W->>W: Проверить подпись и срок действия
    W-->>A: Страница подтверждения
    A->>W: POST /publish-property/id/token + CSRF
    W->>DB: ensure_main_image()
    W->>DB: UPDATE status = Active
    W-->>A: Объект опубликован
```

**Пояснение.** GET-запрос только показывает подтверждение и не меняет данные. Публикация
выполняется POST-запросом после проверки подписи, срока и CSRF-токена. Повторная публикация
невозможна, потому что объект уже не находится в статусе `Draft`.

## 5. Диаграмма последовательности: заявка клиента

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'lineColor': '#475569', 'actorBkg': '#dbeafe', 'actorBorder': '#1d4ed8'}}}%%
sequenceDiagram
    autonumber
    actor C as Клиент
    participant UI as Браузер
    participant W as Flask-приложение
    participant DB as PostgreSQL
    participant Q as Очередь писем
    participant M as SMTP-сервер

    C->>UI: Заполнить форму заявки
    UI->>W: POST /submit-request
    W->>W: CSRF, honeypot, rate limit
    alt Данные корректны
        W->>DB: INSERT leads
        W->>Q: Поставить письмо сотруднику
        Q-->>M: Отправить уведомление
        W-->>UI: 200, success = true
        UI-->>C: Подтверждение заявки
    else Ошибка валидации
        W-->>UI: 400, message
        UI-->>C: Сообщение об ошибке
    end
```

**Пояснение.** Заявка сохраняется до отправки письма. Если SMTP недоступен, клиент всё равно
получает подтверждение, а сотрудник видит заявку в базе.

## 6. Диаграмма состояний объекта недвижимости

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
stateDiagram-v2
    direction TB
    state "Черновик" as Draft
    state "Активен" as Active
    state "Забронирован" as Reserved
    state "Продан" as Sold
    state "Архив" as Archived

    [*] --> Draft : Создание объекта
    Draft --> Active : Публикация по токену
    Active --> Reserved : Бронирование
    Reserved --> Sold : Сделка завершена
    Reserved --> Active : Отмена брони
    Active --> Archived : Снятие с публикации
    Sold --> [*]
    Archived --> [*]

    note right of Draft
        Не виден посетителям
    end note
    note right of Active
        Отображается в каталоге
    end note
```

**Пояснение.** В текущей версии реализованы `Draft` и `Active`. Состояния `Reserved`, `Sold`
и `Archived` относятся к целевой модели и запланированы в дорожной карте.

## 7. Диаграмма классов: доменная модель

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
classDiagram
    direction LR

    class Property {
        +int propertyid
        +int typeid
        +int offerid
        +int statusid
        +string address
        +string country
        +string city
        +int rooms
        +decimal area
        +int yearbuilt
        +decimal price
        +datetime created_at
        +datetime updated_at
        +publish() bool
        +ensureMainImage() void
    }

    class PropertyImage {
        +int imageid
        +int propertyid
        +string imageurl
        +bool ismain
        +int sortorder
    }

    class Lead {
        +int leadid
        +string name
        +string phone
        +string service
        +string country
        +string city
        +string property_type
        +string offer_type
        +string address
        +int rooms
        +decimal area
        +int yearbuilt
        +decimal price
        +string status
        +int propertyid
        +datetime created_at
    }

    class Client {
        +int clientid
        +string clientname
        +string phone
        +string passportdata
        +int type
    }

    class Agent {
        +int agentid
        +string agentname
        +decimal commissionpercent
    }

    class Deal {
        +int dealid
        +string dealnumber
        +date dealdate
        +int propertyid
        +int sellerid
        +int buyerid
        +int agentid
        +decimal saleprice
        +decimal commission
        +decimal dealcost
        +calculateCost() decimal
    }

    class TypeOfProperty {
        +int typeid
        +string naming
    }

    class OfferType {
        +int offerid
        +string offer
    }

    class DealStatus {
        +int statusid
        +string status
    }

    TypeOfProperty "1" --> "0..*" Property : классифицирует
    OfferType "1" --> "0..*" Property : определяет
    DealStatus "1" --> "0..*" Property : задаёт
    Property "1" --> "0..*" PropertyImage : содержит
    Property "1" --> "0..*" Deal : участвует
    Property "1" --> "0..*" Lead : порождает
    Client "1" --> "0..*" Deal : продавец
    Client "1" --> "0..*" Deal : покупатель
    Agent "1" --> "0..*" Deal : ведёт
```

**Пояснение.** Классы соответствуют таблицам PostgreSQL. Методы `publish()`,
`ensureMainImage()` и `calculateCost()` отражают бизнес-операции, которые в реализации
выполняются в приложении или на уровне БД.

## 8. Диаграмма компонентов

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart LR
    Browser["Браузер<br/>HTML, CSS, JavaScript"]:::client

    subgraph APP["Flask-приложение"]
        direction TB
        Router["Маршруты<br/>и контроллеры"]:::component
        Security["CSRF, сессии,<br/>rate limit"]:::component
        Validation["Валидация<br/>и загрузка файлов"]:::component
        Templates["Jinja2-шаблоны"]:::component
        Mail["Очередь<br/>email"]:::component
    end

    DB[("PostgreSQL<br/>insurance")]:::storage
    FS[("Файлы<br/>static/uploads")]:::storage
    SMTP["SMTP-сервер"]:::external

    Browser -->|HTTP| Router
    Router --> Security
    Router --> Validation
    Router --> Templates
    Router -->|SQL| DB
    Validation -->|запись| FS
    Mail -->|SMTP| SMTP
    Templates -->|HTML| Browser

    classDef client fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
    classDef component fill:#eef2ff,stroke:#6366f1,stroke-width:1.5px,color:#1e1b4b
    classDef storage fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
    classDef external fill:#ffedd5,stroke:#ea580c,stroke-width:1.5px,color:#7c2d12
    style APP fill:#f8fafc,stroke:#6366f1,stroke-width:2px,color:#312e81
```

**Пояснение.** Компоненты показывают разделение ответственности: маршруты управляют
запросами, security-компонент проверяет доступ, валидация работает с файлами, шаблоны
формируют HTML, очередь отправляет письма. PostgreSQL и файловое хранилище — данные,
SMTP — внешняя система.

## 9. Диаграмма развёртывания

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart TB
    User["Пользователь<br/>браузер"]:::client

    subgraph SERVER["Сервер приложения"]
        direction TB
        Proxy["Reverse-proxy<br/>Nginx, HTTPS"]:::node
        App["Gunicorn / Flask<br/>main.py"]:::node
        Static["Статические файлы<br/>static/"]:::node
    end

    subgraph DATA["Сервер данных"]
        direction TB
        PG[("PostgreSQL<br/>база insurance")]:::storage
        Uploads[("Файловое хранилище<br/>static/uploads")]:::storage
    end

    SMTP["SMTP-провайдер"]:::external

    User -->|HTTPS| Proxy
    Proxy --> App
    Proxy --> Static
    App -->|SQL| PG
    App -->|файлы| Uploads
    App -->|SMTP| SMTP

    classDef client fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
    classDef node fill:#eef2ff,stroke:#6366f1,stroke-width:1.5px,color:#1e1b4b
    classDef storage fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
    classDef external fill:#ffedd5,stroke:#ea580c,stroke-width:1.5px,color:#7c2d12
    style SERVER fill:#f8fafc,stroke:#6366f1,stroke-width:2px,color:#312e81
    style DATA fill:#f8fafc,stroke:#16a34a,stroke-width:2px,color:#14532d
```

**Пояснение.** В локальной среде роль reverse-proxy и Gunicorn выполняет встроенный сервер
Flask. В продакшене рекомендуется Nginx с HTTPS, WSGI-сервер и отдельный сервер PostgreSQL.

## 10. ER-модель базы данных

```mermaid
erDiagram
    "TYPEOFPROPERTY" ||--o{ "PROPERTIES" : "тип"
    "OFFERTYPE" ||--o{ "PROPERTIES" : "предложение"
    "DEALSTATUS" ||--o{ "PROPERTIES" : "статус"
    "PROPERTIES" ||--o{ "PROPERTY_IMAGES" : "фотографии"
    "PROPERTIES" ||--o{ "DEALS" : "сделки"
    "PROPERTIES" ||--o{ "LEADS" : "заявки"
    "CLIENTS" ||--o{ "DEALS" : "продавец"
    "CLIENTS" ||--o{ "DEALS" : "покупатель"
    "AGENTS" ||--o{ "DEALS" : "агент"

    "TYPEOFPROPERTY" {
        int typeid PK
        varchar naming
    }
    "OFFERTYPE" {
        int offerid PK
        varchar offer
    }
    "DEALSTATUS" {
        int statusid PK
        varchar status
    }
    "PROPERTIES" {
        int propertyid PK
        int typeid FK
        int offerid FK
        int statusid FK
        varchar address
        varchar country
        varchar city
        int rooms
        numeric area
        int yearbuilt
        numeric price
        timestamptz created_at
        timestamptz updated_at
    }
    "PROPERTY_IMAGES" {
        int imageid PK
        int propertyid FK
        varchar imageurl
        boolean ismain
        int sortorder
    }
    "CLIENTS" {
        int clientid PK
        varchar clientname
        varchar phone
        varchar passportdata UK
        int type
    }
    "AGENTS" {
        int agentid PK
        varchar agentname UK
        numeric commissionpercent
    }
    "DEALS" {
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
    "LEADS" {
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

**Пояснение.** ER-модель соответствует `db/schema.sql` и миграции `001_hardening.sql`.
Таблица `property_images` хранит галерею и главное фото, `leads` — заявки, а `deals` —
сделки с расчётными полями. Связь `PROPERTIES → LEADS` показывает, что заявка может быть
связана с черновиком объекта.

## 11. Соответствие моделей требованиям

| Модель | Требования | Состояние |
|---|---|---|
| Варианты использования | BR-01–BR-10 | Общая модель, часть ролей целевая |
| Рабочее место сотрудника | FR-15–FR-21, FR-33, FR-34 | Вход, добавление и публикация реализованы |
| Деятельность | FR-07–FR-14 | Реализовано |
| Последовательность: публикация | FR-15–FR-17 | Реализовано |
| Последовательность: заявка | FR-07–FR-13 | Реализовано |
| Состояния | FR-15–FR-19, BRL-01–BRL-03 | `Draft`/`Active` реализованы |
| Классы | BR-01, BR-05, BR-06 | Соответствует схеме |
| Компоненты | NFR-01–NFR-12 | Соответствует архитектуре |
| Развёртывание | NFR-04, NFR-05, NFR-08 | Локально проверено, продакшен — рекомендации |
| ER | BR-01, BR-02, BR-04 | Соответствует БД |
