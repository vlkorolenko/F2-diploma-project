# РОЗДІЛ 2. ОБҐРУНТУВАННЯ АРХІТЕКТУРНИХ РІШЕНЬ ТА ПРОЄКТУВАННЯ СИСТЕМИ

## 2.1. Обґрунтування архітектурного стилю та патернів проєктування

### 2.1.1. Глобальний архітектурний стиль системи

Для реалізації гібридної системи статичного аудиту коду Java обрано розподілену модульну сервісну архітектуру з асинхронним подієвим ядром (Event-Driven Architecture) та суворим дотриманням принципів чистої архітектури (Clean Architecture / Hexagonal Architecture). Даний макро-стиль зумовлений необхідністю ізоляції важких обчислювальних операцій компіляторного аналізу (Spoon CPG) та локального нейромережевого інференсу (LangChain4j) від синхронного клієнтського шлюзу API Gateway.

Використання асинхронного брокера черг Redis дозволяє декомпозувати навантаження на незалежні воркери, що гарантує виконання нефункціональної вимоги [SRS-NFR-PERF-02](./srs.md#3-non-functional-requirements) щодо підтримки понад 100 RPS на рівні API Gateway. Робота бекенд-сервісів організована в єдиному On-Premises контурі, що задовольняє вимогу [SRS-NFR-SEC-01](./srs.md#3-non-functional-requirements) щодо повної локальної конфіденційності без передачі вихідного коду за межі корпоративного периметра.

### 2.1.2. Інженерні патерни мікрорівня

Всередині критичних компонентів серверного ядра застосовано комплекс перевірених інженерних патернів:

1. **CQRS (Command Query Responsibility Segregation):** Розділено потоки мутації даних (ініціалізація сканування, генерація зрізів коду, створення Pull Request) та потоки читання (отримання звітів для дашборду, рендеринг CPG-графів). Це усуває взаємні блокування в базі даних PostgreSQL.
2. **Repository та Data Mapper:** Забезпечують повне відділення доменних моделей вразливостей від схеми реляційних таблиць та ORM Hibernate, блокуючи проникнення інфраструктурних деталей у бізнес-логіку.
3. **Strategy (Стратегія):** Використовується в аналізаторі Taint Analysis для динамічного підключення правил верифікації різних класів вразливостей (CWE-89 SQLi, CWE-79 XSS, CWE-78 Command Injection, CWE-22 Path Traversal).
4. **Circuit Breaker та Retry:** Реалізовано на рівні взаємодії з локальним інференс-сервером Ollama через Resilience4j. Патерн запобігає каскадним відмовам системи: у разі перевантаження GPU воркер обмежує кількість запитів і скеровує завдання в Dead Letter Queue (DLQ).
5. **Factory та Singleton:** Забезпечують оптимізоване перевикористання екземплярів `Spoon.Launcher` та компіляторного оточення Eclipse JDT Core, мінімізуючи накладні витрати на ініціалізацію JVM.

---

## 2.2. Контекстне та контейнерне моделювання системи (C4 Model: Levels 1–2)

### 2.2.1. Рівень 1: Діаграма системного контексту (System Context Diagram)

Діаграма першого рівня визначає межі системи, ключові ролі користувачів (Person) та зовнішні системи (External Systems).

```mermaid
flowchart TD
    subgraph Enterprise [" Організаційний периметр підприємства "]
        direction TB
        Scanner["<b>Hybrid SAST System</b><br/>[Software System]<br/>Гібридна система статичного аудиту безпеки коду Java"]
        Ollama["<b>Local LLM Inference Engine</b><br/>[External System]<br/>Локальний сервер Ollama (DeepSeek-Coder)"]
    end

    Dev["<b>Software Engineer</b><br/>[Person]<br/>Розробник Java-додатків"]
    Sec["<b>AppSec Auditor</b><br/>[Person]<br/>Інженер з аудиту безпеки коду"]
    GitHub["<b>GitHub / GitLab</b><br/>[External System]<br/>Зовнішній репозиторій вихідного коду"]

    Dev -->|HTTPS / Web Browser| Scanner
    Sec -->|HTTPS / Web Browser| Scanner
    Scanner -->|HTTP / REST порт 11434| Ollama
    Scanner -->|HTTPS / REST API v3| GitHub
```

* **Трасування вимог та протоколи:**
  * Система **Hybrid SAST System** реалізує вимогу [SRS-FUN-01](./srs.md#2-functional-requirements) щодо прийому коду Java через веб-інтерфейс або посилання на GitHub.
  * Контейнер **Local LLM Inference Engine** забезпечує дотримання вимоги [SRS-NFR-SEC-01](./srs.md#3-non-functional-requirements) щодо On-Premises ізоляції.
  * Інтеграція з **GitHub / GitLab** відповідає за відкриття верифікованих Pull Request за вимогою [SRS-FUN-08](./srs.md#2-functional-requirements).

### 2.2.2. Рівень 2: Діаграма контейнерів (Container Diagram)

Діаграма другого рівня деталізує систему до окремо розгорнутих сервісів у Docker-контейнерах.

```mermaid
flowchart TD
    User["<b>User / Security Engineer</b><br/>[Person]<br/>Розробник або аналітик безпеки"]

    subgraph Platform [" Контейнерний контур (Hybrid SAST Platform) "]
        direction TB
        SPA["<b>Web Frontend SPA</b><br/>[React 18, Vite, Cytoscape.js]<br/>Клієнтський дашборд: граф атаки, diff коду та створення PR"]
        Gateway["<b>API Gateway / Backend Core</b><br/>[Spring Boot 3, Java 21]<br/>Автентифікація, сесії та координація задач"]
        CPG["<b>CPG & Slicing Engine</b><br/>[Java 21, Spoon, JGraphT]<br/>Побудова AST/CFG/DFG та Taint Slicing"]
        Worker["<b>AI Remediation Worker</b><br/>[Java 21, LangChain4j]<br/>Інференс LLM та компіляторна валідація"]
        DB[("<b>PostgreSQL Database</b><br/>[PostgreSQL 16]<br/>Звіти аудитів, метадані та класифікатор CWE")]
        Redis[("<b>Redis Broker</b><br/>[Redis 7]<br/>Черги асинхронних завдань та кеш зрізів")]
    end

    LLM["<b>Local LLM Container</b><br/>[Ollama Engine]<br/>Локальний нейромережевий інференс"]
    GitHubExt["<b>GitHub API</b><br/>[REST API v3]<br/>Зовнішня система контролю версій"]

    User -->|HTTPS / Browser| SPA
    SPA -->|HTTPS / REST JSON| Gateway
    Gateway -->|JDBC / TCP порт 5432| DB
    Gateway -->|RESP / TCP порт 6379| Redis
    Redis -->|RESP / TCP| CPG
    CPG -->|RESP / TCP| Redis
    Redis -->|RESP / TCP| Worker
    Worker -->|HTTP / REST порт 11434| LLM
    Worker -->|HTTPS / REST API v3| GitHubExt
```

* **Трасування архітектурних рішень та вимог:**
  * Контейнер **CPG & Slicing Engine** спирається на прийняте рішення [ADR-001](./adr/0001-choice-of-technology.md) щодо використання Spoon та JGraphT.
  * Контейнер **AI Remediation Worker** виконує вимоги [SRS-FUN-06](./srs.md#2-functional-requirements) та [SRS-FUN-07](./srs.md#2-functional-requirements).
  * Брокер **Redis Broker** забезпечує відмовостійкість за вимогою [SRS-NFR-REL-01](./srs.md#3-non-functional-requirements).

---

## 2.3. Компонентне моделювання та опис серверного ядра (C4 Model: Level 3)

### 2.3.1. Діаграма компонентів критичного сервісу (CPG & Slicing Engine)

```mermaid
flowchart TD
    QueueIn[("<b>Redis Task Queue</b><br/>[Черга завдань аналізу]")]
    QueueOut[("<b>Redis Slice Queue</b><br/>[Черга зрізів для LLM]")]

    subgraph Engine [" CPG & Slicing Engine (Clean Architecture) "]
        direction TB
        
        subgraph Inbound [" Вхідний шар (Inbound Adapters) "]
            Consumer["<b>AnalysisTaskConsumer</b><br/>[Spring AMQP / Redis Listener]<br/>Прийом повідомлень на аудит"]
            Validator["<b>TaskPayloadValidator</b><br/>[Spring Validation]<br/>Валідація структури DTO"]
            Handler["<b>GlobalErrorHandler</b><br/>[Exception Handler]<br/>Обробка збоїв компілятора та відправка в DLQ"]
        end

        subgraph Application [" Шар застосунку (Application Services) "]
            Coordinator["<b>WorkflowCoordinator</b><br/>[Application Service]<br/>Координація етапів: Parse -> CPG -> Slice"]
        end

        subgraph Domain [" Доменне ядро (Domain Core Services) "]
            AstBuilder["<b>SpoonAstModelBuilder</b><br/>[Eclipse JDT Core]<br/>Синтаксичний розбір та типи"]
            CfgBuilder["<b>ControlFlowGraphBuilder</b><br/>[CFG Builder]<br/>Граф переходів та умов"]
            DfgBuilder["<b>DataFlowGraphBuilder</b><br/>[DFG Builder]<br/>Def-Use ланцюжки даних"]
            CpgIntegrator["<b>CpgIntegrator</b><br/>[JGraphT Integration]<br/>Синтез мультиграфа CPG"]
            TaintAnalyzer["<b>TaintAnalyzer</b><br/>[Taint Traversal]<br/>Пошук Source-to-Sink за CWE"]
            Slicer["<b>ContextProgramSlicer</b><br/>[Program Slicing]<br/>Вилучення зрізу 15-30 рядків"]
        end

        subgraph Outbound [" Вихідний шар (Outbound Adapters) "]
            Publisher["<b>SlicePublisher</b><br/>[Redis Adapter]<br/>Серіалізація та публікація зрізу"]
        end
    end

    QueueIn -->|RESP / TCP| Consumer
    Consumer -->|Java Call| Validator
    Validator -->|Method Call| Coordinator
    Coordinator -.->|Exception Handle| Handler

    Coordinator -->|Interface Call / DI| AstBuilder
    AstBuilder -->|AST Model| CfgBuilder
    AstBuilder -->|Symbol Table| DfgBuilder
    CfgBuilder -->|CFG Edges| CpgIntegrator
    DfgBuilder -->|DFG Edges| CpgIntegrator

    CpgIntegrator -->|CPG Multigraph| TaintAnalyzer
    TaintAnalyzer -->|Taint Path Coordinates| Slicer
    Slicer -->|Code Slice DTO| Publisher
    Publisher -->|RESP / TCP| QueueOut
```

### 2.3.2. Текстова експлікація серверних рівнів

1. **Inbound Layer (Вхідний шар):** Компонент `AnalysisTaskConsumer` підписується на чергу Redis `cpg-analysis-tasks`. Отриманий JSON десеріалізується та передається у `TaskPayloadValidator`, який перевіряє цілісність UUID та відсутність шляхових ін'єкцій у назвах файлів. У разі виникнення непередбачених помилок `GlobalErrorHandler` фіксує стек-трейс та переміщує повідомлення у Dead Letter Queue (DLQ).
2. **Application Layer (Шар застосунку):** Компонент `WorkflowCoordinator` виступає фасадом доменного ядра, управляючи життєвим циклом обробки: завантаження вихідних файлів у пам'ять, ініціалізація парсерів, запуск аналізу потоків зараження та передача зрізу у вихідний шар.
3. **Domain Core (Доменне ядро):**
   * `SpoonAstModelBuilder` розбирає вихідний код Java через Eclipse JDT Compiler із 100% розв'язанням типів.
   * `ControlFlowGraphBuilder` формує граф переходів та умовних операторів.
   * `DataFlowGraphBuilder` виділяє ланцюжки залежностей даних (Def-Use).
   * `CpgIntegrator` поєднує ребра у мультиграф на базі JGraphT.
   * `TaintAnalyzer` виконує трасування від джерел введення (`Sources`) до критичних точок (`Sinks`) за правилами CWE.
   * `ContextProgramSlicer` відсікає надлишковий код, залишаючи 15–30 рядків контексту.
4. **Outbound Layer (Вихідний шар):** Адаптер `SlicePublisher` серіалізує нормалізований зріз коду та публікує подію у чергу `redis-slice-queue` для обробки воркером LangChain4j.

---

## 2.4. Контур безпеки програмного рішення (Application Security)

Безпека системи спроєктована за принципом Security-by-Design з урахуванням стандартів OWASP Top 10:2021 та вимог захисту конфіденційного коду.

### 2.4.1. Автентифікація, авторизація та захист токенів

1. **JWT Bearer Authentication:** Доступ до API регулюється криптографічно підписаними токенами JWT (алгоритм RS256 на основі асиметричної пари ключів RSA-2048). Термін життя access-токенів становить 15 хвилин, refresh-токенів — 7 діб.
2. **RBAC/ABAC Guards:** Впроваджено рольовий контроль доступу (`ROLE_DEVELOPER`, `ROLE_APPSEC_AUDITOR`, `ROLE_ADMIN`). Додатково атрибутивний контроль перевіряє право доступу користувача до конкретного `repository_id` для виключення вразливостей класу BOLA / IDOR (Broken Object Level Authorization).
3. **Хешування паролів та секретів:** Для збереження паролів облікових записів та токенів доступу GitHub застосовано алгоритм **Argon2id** (пам'ять 64 МБ, 3 ітерації, 4 паралельні потоки), рекомендований OWASP Password Storage Cheat Sheet.

### 2.4.2. Інженерний захист серверного ядра від атак

* **Захист від Mass Assignment:** Усі вхідні дані проходять сувору валідацію через типізовані DTO з анотаціями `@NotNull`, `@Size`, `@Pattern`. Ін'єкція невідомих полів блокується на рівні десеріалізатора Jackson (`FAIL_ON_UNKNOWN_PROPERTIES`).
* **Захист від DoS та вичерпання ресурсів:** Впроваджено Rate Limiting за алгоритмом Token Bucket на рівні API Gateway через Redis: ліміт 100 запитів на хвилину для загальних ендпоінтів та 5 запитів на хвилину для завантаження репозиторіїв. Максимальний розмір завантажуваного архіву обмежено 100 МБ.
* **Audit Logging:** Усі події автентифікації, зміни прав доступу, запуску сканувань та публікації Pull Request фіксуються в захищеному аудиторському лозі із збереженням IP-адреси, User-Agent та цифрового відбитку сесії.
* **Безпека секретів:** Жоден пароль чи ключ не зберігається у кодовій базі; конфігурація завантажується виключно через безпечні змінні оточення (Environment Variables) у контейнерах Docker.

---

## 2.5. Специфікація міжсервісних контрактів та топологія API-маршрутів

Міжсервісна взаємодія стандартизована за методологією API-First у форматі **OpenAPI 3.0.3**.

* **Машинозчитуваний файл контракту:** [docs/api/openapi.yaml](./api/openapi.yaml)

### 2.5.1. Топологічна матриця API-маршрутів системи

| ID маршруту | HTTP метод | Топологічний шлях (URI) | Вхідний Payload / Параметри | Призначення операції | Контейнер C4 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **API-REQ-01** | `POST` | `/api/v1/audits/upload` | `multipart/form-data` (ZIP, git_url, branch) | Прийом та первинна реєстрація кодової бази | `API Gateway` |
| **API-REQ-02** | `POST` | `/api/v1/audits/{id}/analyze` | JSON `AnalysisConfigRequest` (глибина, правила CWE) | Асинхронний запуск компіляторного аналізу CPG | `API Gateway -> Redis` |
| **API-REQ-03** | `GET` | `/api/v1/audits/{id}/findings` | Query: `page=1`, `limit=20`, `severity`, `status` | Пагінована вибірка верифікованих вразливостей | `API Gateway -> PostgreSQL` |
| **API-REQ-04** | `POST` | `/api/v1/audits/{id}/findings/{f_id}/remediate` | JSON `RemediationRequest` (target_branch, token) | Синтез патчу мовною моделлю та відкриття PR | `AI Remediation Worker` |

### 2.5.2. Покроковий опис наскрізних потоків даних (Data Flows)

1. **Крок 1 (Завантаження коду):** Клієнтський SPA-додаток відправляє `POST /api/v1/audits/upload` з архівом Java-проєкту. API Gateway перевіряє JWT токен, валідує ліміт розміру (Max Body Size $\le 100$ MB) та зберігає метадані в PostgreSQL.
2. **Крок 2 (Черга аналізу):** Користувач ініціює аналіз `POST /api/v1/audits/{id}/analyze`. Gateway публікує подію у чергу Redis `cpg-analysis-tasks`.
3. **Крок 3 (Побудова CPG та слайсинг):** Контейнер `CPG & Slicing Engine` вичитує повідомлення, будує CPG-граф, виконує Taint-аналіз, формує кодові зрізи на 15–30 рядків та зберігає знахідки у PostgreSQL.
4. **Крок 4 (Автоматичний патчинг):** При запиті на усунення вразливості `AI Remediation Worker` передає зріз у локальну LLM через LangChain4j, перевіряє згенерований патч у JavaCompiler та створює Pull Request у репозиторій розробника через GitHub API.

---

## 2.6. Моделювання користувацького досвіду та транзакційних сценаріїв (Use Cases)

### 2.6.1. Діаграма прецедентів (UML Use Case Diagram)

Графічну модель поведінкового контуру системи спроєктовано за стандартами UML за допомогою спеціалізованого CASE-інструменту.

![UML Use Case Diagram](./images/use_case_diagram.png)

### 2.6.2. Специфікація прецеденту UC-01: Запуск аудиту безпеки коду Java

* **ID та назва прецеденту:** `UC-01: Запуск аудиту безпеки коду Java`
* **Первинний актор:** `Software Engineer` (Розробник Java)
* **Вторинні актори:** `GitHub API` (зовнішній Git-сервіс)
* **Короткий опис:** Забезпечує завантаження кодової бази, синтаксичний розбір через Spoon AST, побудову CPG-графа, алгоритмічний Taint-аналіз та фіксацію знайдених вразливостей.
* **Preconditions (Передумови):**
  * *Продуктові:* Користувач автентифікований, має роль `ROLE_DEVELOPER`, токен сесії валідний.
  * *Інфраструктурні:* Сервіс Redis повертає `PONG`, база даних PostgreSQL доступна, вільне місце на диску $\ge 10$ ГБ.

#### Таблиця Main Success Scenario (Happy Path UC-01)

| Крок | Дія Актора | Реакція та системна відповідь сервера |
| :---: | :--- | :--- |
| **1** | Користувач вказує URL репозиторію та тисне «Аналізувати» | Фронтенд валідує URL та надсилає `POST /api/v1/audits/upload` |
| **2** | Клієнт очікує завершення первинної ініціалізації | API Gateway клонує репозиторій за токеном та створює запис в `repositories` |
| **3** | Клієнтський дашборд надсилає `POST /api/v1/audits/{id}/analyze` | Gateway публікує подію в Redis, змінює статус сесії на `ANALYZING` |
| **4** | Користувач спостерігає за індикатором прогресу | `CPG & Slicing Engine` вичитує задачу, будує CPG (AST+CFG+DFG) |
| **5** | Система завершує обхід графів | Модуль Taint-аналізу виявляє Taint Paths, зберігає records у `findings` |
| **6** | Інтерфейс автоматично оновлює стан сесії | Gateway повертає статус `COMPLETED`, фронтенд рендерить таблицю дефектів |

* **Postconditions (Постумови):** Створено сесію в `audit_sessions` зі статусом `COMPLETED`, таблиця `findings` наповнена виявленими CWE-знахідками.
* **Alternative Flow (AF-01A: Вибір кастомного набору правил):** На кроці 3 користувач обирає лише CWE-89. Система передає фільтр у конфігурацію, сканер пропускає інші категорії та повертається на крок 4.
* **Exception Flow (EF-01A: Некомпільований код або синтаксичний збій):** Якщо синтаксичний аналізатор виявляє фатальні помилки парсингу в коді клієнта, `GlobalErrorHandler` переводить сесію у статус `FAILED`, формує інженерний звіт про помилки компіляції та сповіщає користувача у браузері без падіння воркера.

---

### 2.6.3. Специфікація прецеденту UC-02: Інтерактивний тріаж ланцюжка Taint Path

* **ID та назва прецеденту:** `UC-02: Інтерактивний тріаж ланцюжка Taint Path`
* **Первинний актор:** `AppSec Auditor` (Інженер з безпеки)
* **Короткий опис:** Дослідження графової моделі розповсюдження вразливості від точки введення до критичної функції та підтвердження або спростування факту вразливості.
* **Preconditions:** Користувач авторизований як `ROLE_APPSEC_AUDITOR`, сесія аудиту має статус `COMPLETED`.

#### Таблиця Main Success Scenario (Happy Path UC-02)

| Крок | Дія Актора | Реакція та системна відповідь сервера |
| :---: | :--- | :--- |
| **1** | Аудитор обирає вразливість зі списку на дашборді | Фронтенд запитує `GET /api/v1/audits/{id}/findings/{f_id}` |
| **2** | Аудитор перемикається на вкладку «Граф атаки» | Фронтенд рендерить інтерактивний CPG-граф через Cytoscape.js |
| **3** | Аудитор досліджує проміжні вузли від Source до Sink | Система підсвічує червоним кольором ребра передачі небезпечних даних |
| **4** | Аудитор натискає кнопку «Підтвердити вразливість» | Фронтенд надсилає запит на зміну статусу знахідки |
| **5** | Система оновлює стан знахідки | Сервер оновлює статус у базі на `CONFIRMED` та логує подію в аудит-журнал |

* **Postconditions:** Запис у таблиці `findings` переведено у статус `CONFIRMED`.
* **Alternative Flow (AF-02A: Маркування як False Positive):** Якщо аудитор бачить валідний сторонній санітизатор, він тисне «Хибне спрацьовування». Статус змінюється на `FALSE_POSITIVE`, запис приховується з активного звіту.

---

### 2.6.4. Специфікація прецеденту UC-03: Синтез патчу та генерація Pull Request

* **ID та назва прецеденту:** `UC-03: Синтез патчу та генерація Pull Request`
* **Первинний актор:** `Software Engineer`
* **Вторинні актори:** `Local LLM Engine`, `GitHub API`
* **Короткий опис:** Виклик локальної моделі для виправлення вразливого кодового зрізу, валідація патчу в JavaCompiler та відкриття Pull Request.
* **Preconditions:** Знахідка має статус `CONFIRMED`, сервіс Ollama активний, надано Personal Access Token до GitHub.

#### Таблиця Main Success Scenario (Happy Path UC-03)

| Крок | Дія Актора | Реакція та системна відповідь сервера |
| :---: | :--- | :--- |
| **1** | Користувач тисне «Застосувати виправлення» у вкладці Diff | Фронтенд надсилає `POST /api/v1/audits/{id}/findings/{f_id}/remediate` |
| **2** | Клієнт спостерігає за статусом генерації | `AI Worker` передає зріз коду до локальної моделі DeepSeek-Coder |
| **3** | Модель повертає згенерований синтаксичний блок | Воркер замінює AST-вузол через Spoon та викликає `JavaCompiler.compile()` |
| **4** | Компілятор повертає 0 помилок | Сервер створює нову гілку `security-patch/cwe-89-fix` у GitHub |
| **5** | Сервер формує Pull Request через GitHub API | GitHub повертає URL створеного PR, сервер зберігає запис у `remediation_patches` |
| **6** | Інтерфейс виводить зелене вікно успіху | Фронтенд відображає пряме посилання на відкритий Pull Request |

* **Postconditions:** Створено запис у `remediation_patches`, відкрито PR на GitHub.
* **Exception Flow (EF-03A: Патч не пройшов компіляцію після 3 спроб):** Якщо `JavaCompiler` виявляє синтаксичні помилки, воркер передає діагностику компілятора назад у LLM. Якщо після 3 ітерацій код не компілюється, процес скасовується, Pull Request НЕ створюється, користувач отримує помилку `400 COMPILATION_FAILED` зі списком діагностичних повідомлень.

---

## 2.7. Проєктування та моделювання баз даних (Data Layer Engineering)

Шар збереження даних спроєктовано для СУБД **PostgreSQL 16** у Третій нормальній формі (3NF).

```mermaid
erDiagram
    REPOSITORIES ||--o{ AUDIT_SESSIONS : "ініціює"
    AUDIT_SESSIONS ||--o{ FINDINGS : "містить"
    VULNERABILITY_TYPES ||--o{ FINDINGS : "класифікує"
    FINDINGS ||--|| TAINT_PATHS : "деталізується"
    FINDINGS ||--o| REMEDIATION_PATCHES : "виправляється"

    REPOSITORIES {
        uuid id PK "Унікальний UUID репозиторію"
        varchar name "Назва проєкту / артефакту"
        varchar git_url "URL адреса репозиторію"
        varchar default_branch "Гілка за замовчуванням (main)"
        varchar access_token_hash "Захешований токен доступу"
        timestamp created_at "Мітка часу створення"
        timestamp updated_at "Мітка часу модифікації"
        timestamp deleted_at "Мітка Soft Delete"
    }

    AUDIT_SESSIONS {
        uuid id PK "Унікальний UUID сесії"
        uuid repository_id FK "Зовнішній ключ на REPOSITORIES"
        varchar status "QUEUED, ANALYZING, COMPLETED, FAILED"
        int total_loc "Загальна кількість рядків коду"
        int scanned_classes "Кількість розібраних класів"
        float execution_time_sec "Загальний час виконання аналізу"
        timestamp started_at "Час старту сканування"
        timestamp finished_at "Час завершення сесії"
    }

    VULNERABILITY_TYPES {
        varchar cwe_code PK "Унікальний код CWE (напр. CWE-89)"
        varchar title "Офіційна назва за стандартом MITRE"
        varchar severity "LOW, MEDIUM, HIGH, CRITICAL"
        text remediation_guide "Рекомендації щодо усунення"
    }

    FINDINGS {
        uuid id PK "Унікальний UUID знахідки"
        uuid session_id FK "Зовнішній ключ на AUDIT_SESSIONS"
        varchar cwe_code FK "Зовнішній ключ на VULNERABILITY_TYPES"
        varchar file_path "Відносний шлях до Java-файлу"
        int line_number "Номер рядка вразливого виклику"
        text code_slice "Вилучений кодовий зріз (15-30 рядків)"
        varchar status "NEW, CONFIRMED, FALSE_POSITIVE, REMEDIATED"
        float confidence_score "Ймовірність вразливості (0.0-1.0)"
        timestamp created_at "Час детекції"
    }

    TAINT_PATHS {
        uuid id PK "Унікальний UUID шляху"
        uuid finding_id FK "Зовнішній ключ на FINDINGS (1:1)"
        varchar source_element "Точка входу даних (Source)"
        varchar sink_element "Точка вразливого виконання (Sink)"
        int path_length "Кількість кроків у графі CPG"
        jsonb intermediate_nodes "Масив проміжних викликів і змінних"
    }

    REMEDIATION_PATCHES {
        uuid id PK "Унікальний UUID патчу"
        uuid finding_id FK "Зовнішній ключ на FINDINGS (1:1)"
        text diff_content "Unified Diff синтаксичного виправлення"
        boolean is_compiled "Результат JavaCompiler валідації"
        varchar pr_url "Посилання на відкритий GitHub PR"
        timestamp applied_at "Час застосування патчу"
    }
```

* **План індексування:**
  * B-Tree індекси на всіх зовнішніх ключах `repository_id`, `session_id`, `cwe_code`, `finding_id`.
  * Композитний індекс `CREATE INDEX idx_findings_session_status ON findings(session_id, status);`.
  * Інвертований індекс GIN `CREATE INDEX idx_taint_nodes_gin ON taint_paths USING GIN (intermediate_nodes);`.

---

## 2.8. Інтеграційний аудит та висновок про готовність архітектури до реалізації

Проведено наскрізну верифікацію узгодженості між шаром даних (ERD), інтерфейсними контрактами (OpenAPI 3.0), діаграмами Use Cases та алгоритмами.

### 2.8.1. Матриця перехресної верифікації

| Сутність / Інваріант | Схема даних (ERD PostgreSQL) | API-контракт (OpenAPI 3.0) | Модель Use Cases / Сценарії | Статус консистентності |
| :--- | :--- | :--- | :--- | :---: |
| **Ідентифікатори (ID)** | `UUID` (128 bit) у всіх таблицях | `format: uuid` у всіх path/body | Використання генератора `UUID` | **Консистентно** |
| **Статуси сесій аудиту** | `VARCHAR` (QUEUED, ANALYZING, COMPLETED, FAILED) | `enum` [QUEUED, ANALYZING, COMPLETED, FAILED] | Статуси сесій у кроках UC-01 | **Консистентно** |
| **Класифікація загроз** | `cwe_code` (VARCHAR PK/FK) | `cwe_code` (String, напр. CWE-89) | Вхідні фільтри та картки дефектів | **Консистентно** |
| **Кодовий зріз (Slice)** | `text code_slice` (15–30 рядків) | `string code_slice` | Зріз у кроці UC-03 для передачі в LLM | **Консистентно** |
| **Результат виправлення** | `remediation_patches` (`is_compiled`, `pr_url`) | `RemediationResult` (`compilation_verified`, `pr_url`) | Перевірка в кроках UC-03 Happy Path | **Консистентно** |

### 2.8.2. Висновок Production Readiness

Критичних блокерів або розбіжностей у типах даних не виявлено. Архітектурне ядро Розділу 2 повністю узгоджено і готове до старту розробки в Розділі 3.

---

## 2.9. Моделювання логіки критичних вузлів (Академічний нормоконтроль)

### 2.9.1. Алгоритм 1: Побудова CPG та міжпроцедурний Taint Analysis

```mermaid
flowchart TD
    Start(["Термінатор: Початок алгоритму 1"]) --> InputData[/"Дані: Вихідні файли Java Files[1..N], База правил CWE_Rules[1..M]"/]
    InputData --> InitVars["Процес: i := 1, CPG := (V := ∅, E := ∅), TaintPaths := []"]

    LoopFiles{"Рішення: i <= N AND Files[i] != null"}
    InitVars --> LoopFiles

    LoopFiles -- Так --> ParseAst["Процес: AST[i] := SpoonParser.buildModel(Files[i])<br/>CFG[i] := ControlFlowBuilder.build(AST[i])<br/>DFG[i] := DataFlowBuilder.build(AST[i])"]
    ParseAst --> MergeCPG["Процес: CPG.V := CPG.V ∪ AST[i].nodes<br/>CPG.E := CPG.E ∪ CFG[i].edges ∪ DFG[i].edges<br/>i := i + 1"]
    MergeCPG --> LoopFiles

    LoopFiles -- Ні --> CheckEmpty{"Рішення: CPG.V = ∅ OR CPG.E = ∅"}
    CheckEmpty -- Так --> RaiseEmptyError["Процес: ErrorStatus := 'EMPTY_CODE_BASE_ERROR'"]
    RaiseEmptyError --> ReturnError[/"Дані: Повернення ErrorStatus"/]
    ReturnError --> Finish(["Термінатор: Кінець"])

    CheckEmpty -- Ні --> InitTaint["Процес: j := 1, Sources := findSources(CPG), Sinks := findSinks(CPG)"]
    InitTaint --> LoopRules{"Рішення: j <= |Sinks|"}

    LoopRules -- Так --> TraverseGraph["Процес: Path[j] := GraphTraversal.findPath(Sources, Sinks[j], CPG)<br/>IsSanitized := checkSanitization(Path[j])"]
    TraverseGraph --> DecisionSanitized{"Рішення: Path[j] != null AND IsSanitized = false"}
    
    DecisionSanitized -- Так --> AppendPath["Процес: TaintPaths := TaintPaths ∪ {Path[j]}"]
    DecisionSanitized -- Ні --> SkipPath["Процес: Ігнорування безпечного шляху"]
    
    AppendPath --> IncJ["Процес: j := j + 1"]
    SkipPath --> IncJ
    IncJ --> LoopRules

    LoopRules -- Ні --> ReturnResult[/"Дані: Вивід множини вразливих ланцюжків TaintPaths"/]
    ReturnResult --> Finish
```

### 2.9.2. Алгоритм 2: Контекстний зворотний Program Slicing (15–30 рядків)

```mermaid
flowchart TD
    Start2(["Термінатор: Початок алгоритму 2"]) --> InputSlice[/"Дані: Вразливий шлях TaintPath, Граф CPG, Ліміт глибини MaxHops := 25"/]
    InputSlice --> InitSlice["Процес: SliceNodes := {TaintPath.sink}, Worklist := [TaintPath.sink], CurrentHop := 0"]

    LoopWorklist{"Рішення: Worklist != ∅ AND CurrentHop < MaxHops"}
    InitSlice --> LoopWorklist

    LoopWorklist -- Так --> PopNode["Процес: CurrentNode := Worklist.pop()<br/>Predecessors := CPG.getIncomingDataEdges(CurrentNode) ∪ CPG.getIncomingControlEdges(CurrentNode)"]
    PopNode --> InnerLoopInit["Процес: k := 1"]

    InnerLoop{"Рішення: k <= |Predecessors|"}
    InnerLoopInit --> InnerLoop

    InnerLoop -- Так --> CheckPred{"Рішення: Predecessors[k] NOT IN SliceNodes"}
    CheckPred -- Так --> AddSlice["Процес: SliceNodes := SliceNodes ∪ {Predecessors[k]}<br/>Worklist.push(Predecessors[k])"]
    CheckPred -- Ні --> NextPred["Процес: Пропуск дубліката"]
    
    AddSlice --> IncK["Процес: k := k + 1"]
    NextPred --> IncK
    IncK --> InnerLoop

    InnerLoop -- Ні --> IncHop["Процес: CurrentHop := CurrentHop + 1"]
    IncHop --> LoopWorklist

    LoopWorklist -- Ні --> FilterCode["Процес: RawCode := SpoonCodeGenerator.generateSource(SliceNodes)<br/>CleanSlice := removeCommentsAndDeadBranches(RawCode)<br/>LinesCount := countLines(CleanSlice)"]
    FilterCode --> CheckLines{"Рішення: LinesCount >= 10 AND LinesCount <= 50"}

    CheckLines -- Так --> SuccessSlice[/"Дані: Результат CleanSlice (15-30 рядків)"/]
    CheckLines -- Ні --> FallbackSlice["Процес: CleanSlice := truncateToContextWindow(CleanSlice, 30)"]
    FallbackSlice --> SuccessSlice
    SuccessSlice --> Finish2(["Термінатор: Кінець"])
```

### 2.9.3. Алгоритм 3: Конвеєр ШІ-ремедіації та Compiler-in-the-Loop валідації

```mermaid
flowchart TD
    Start3(["Термінатор: Початок алгоритму 3"]) --> InputAI[/"Дані: CleanSlice, CWE_Code, RepoMetadata, TargetBranch := 'main'"/]
    InputAI --> InitRetry["Процес: Attempts := 0, MaxAttempts := 3, IsValidPatch := false"]

    LoopAttempts{"Рішення: Attempts < MaxAttempts AND IsValidPatch = false"}
    InitRetry --> LoopAttempts

    LoopAttempts -- Так --> InvokeLLM["Процес: Prompt := constructPrompt(CleanSlice, CWE_Code)<br/>LLM_Response := LangChain4j.generate(Prompt)<br/>GeneratedPatch := parseDiff(LLM_Response)"]
    InvokeLLM --> ApplyPatch["Процес: ModifiedAST := SpoonModifier.applyPatch(CleanSlice, GeneratedPatch)"]
    ApplyPatch --> CompileSandbox["Процес: CompilerErrors := JavaCompilerSandbox.compile(ModifiedAST)"]

    CheckCompile{"Рішення: CompilerErrors = ∅"}
    CompileSandbox --> CheckCompile

    CheckCompile -- Так --> SetSuccess["Процес: IsValidPatch := true"]
    CheckCompile -- Ні --> IncAttempt["Процес: Attempts := Attempts + 1<br/>Prompt := appendCompilerDiagnostics(Prompt, CompilerErrors)"]
    
    SetSuccess --> LoopAttempts
    IncAttempt --> LoopAttempts

    LoopAttempts -- Ні --> FinalCheck{"Рішення: IsValidPatch = true"}
    FinalCheck -- Так --> GitOps["Процес: NewBranch := 'security-patch/' + UUID.random()<br/>GitClient.createBranch(NewBranch)<br/>GitClient.commitPatch(GeneratedPatch)<br/>PR_Url := GitClient.openPullRequest(NewBranch, TargetBranch)"]
    GitOps --> OutSuccess[/"Дані: Статус 'SUCCESS', PR_Url, GeneratedPatch"/]
    OutSuccess --> Finish3(["Термінатор: Кінець"])

    FinalCheck -- Ні --> OutFail["Процес: LogAuditError('COMPILER_VALIDATION_FAILED_AFTER_RETRIES')"]
    OutFail --> OutFailData[/"Дані: Статус 'FAILED', Помилки компілятора"/]
    OutFailData --> Finish3
```

---

## Висновки до розділу 2

1. Спроєктовано повну багаторівневу архітектуру системи на основі C4 Model (Context, Container, Component). Обґрунтовано вибір розподіленої подієвої парадигми (Event-Driven) у поєднанні з принципами чистої архітектури (Clean Architecture), що гарантує горизонтальну масштабованість та ізоляцію компіляторного ядра аналізу.
2. Розроблено та зафіксовано в індустріальних стандартах усі ключові міжсервісні контракти: специфікацію OpenAPI 3.0.3 із повною типізацією DTO, схемою автентифікації JWT Bearer, захистом від атак OWASP Top 10 та реляційну модель бази даних PostgreSQL 16 у 3NF з оптимізованим планом індексування (B-Tree + GIN).
3. Здійснено математичну формалізацію поведінки системи: побудовано UML Use Case діаграму та розроблено суворі транзакційні матриці прецедентів із детальним описом Happy Path, Alternative Flows та Exception Flows. Проведено перехресний інтеграційний аудит, який підтвердив 100% готовність архітектурного проєкту до програмної реалізації у Розділі 3.
