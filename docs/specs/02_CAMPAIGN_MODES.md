# SZ-SPEC-02 — Режимы и мастер кампании

**Milestone:** P0/P1/P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Comprehensive, Command, Statecraft, Sandbox, Observer, FFA, team, shared-country; разные роли, но один симулятор. Делегирование экономики/сил не дает бонусных ресурсов.

## 2. Модель и абстрактные формулы

Eligible=dateValid∧contentMatch∧seatFree∧rulesCompatible.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `CampaignDraft{date,seed,country,mode,rules,lock}`
- `Seat{country,roles,controller,status}`
- `LobbyRules{visibility,teams,speedPolicy,maxPlayers}`

## 4. Состояния и инварианты

Draft: incomplete→validated→materialized; seat: open→reserved→occupied→disconnected→fallback/open.

Reserve timeout uses server admission time, not accelerated game clock; a disconnected role cannot keep authoring commands.

## 5. Команды, проверки и UX

### SZ-02-C01 — `Campaign.Create`

- Payload: `draft:CampaignDraft; expectedHash:Hash`.
- Предусловия и переход: Валидировать дату, страну, моды; получить исходный snapshot.
- Граничное условие: Ошибка покрытия явно отображена, не silently заменяется современной картой.
- UI / проверяемый сценарий: Мастер дата→правила→страна→проверка; одинаковый seed и lock дают один hash.

### SZ-02-C02 — `Lobby.ReserveSeat`

- Payload: `seatId:Id; roles:Set`.
- Предусловия и переход: Атомарная бронь с TTL; сервер подтверждает роль.
- Граничное условие: Два клиента на один слот — ровно один успех.
- UI / проверяемый сценарий: Список мест и статусы.

### SZ-02-C03 — `Campaign.ApplyMode`

- Payload: `mode:Enum; delegated:Set`.
- Предусловия и переход: Проверить правила сессии; переназначить контроллеров доменов.
- Граничное условие: Observer не изменяет мир; смена режима не отменяет контракты.
- UI / проверяемый сценарий: Выбор режима; бот и игрок используют одинаковый bus.

## 6. Межсистемные связи

- [01 Концепция и цикл игры](01_PRODUCT_VISION.md)
- [03 Календарь, время и scheduler](03_CALENDAR_SIMULATION_CLOCK.md)
- [07 Сценарии и будущее](07_SCENARIOS_FUTURE_GENERATION.md)
- [12 Кабинет и AI-министры](12_CABINET_DELEGATION.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-02-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Права режимов, настройка и жизненный цикл сессии

| Режим | Игрок | Бот | Особое ограничение |
|---|---|---|---|
| Comprehensive | все разрешенные ведомства | страны без человека | обычные законы и бюджет |
| Command | абстрактное управление силами | экономика и политика по мандату | не отменяет ресурсные требования |
| Statecraft | политика, экономика, дипломатия | силы по мандату | пользователь может отозвать делегирование |
| Sandbox | управляемый редактор | опционально | taint и явные обходы |
| Observer | только чтение | все страны | политика видимости |
| FFA | ограниченный слот страны | незанятые страны | серверные правила и роли |
| Team | собственная страна | по настройке | team не договор |
| Shared-state | одна/несколько министерских ролей | не занятые области | эксклюзивность capability |
Мастер сохраняет локальный черновик: дата, seed (отображать и копировать), язык, набор правил, выбранный scenario, политика источников, точный mod lock, желаемая страна. На экране страны показать название на дату, столица, территория, доступность данных, текущий режим и базовые показатели с единицами. Для исторически неизвестной величины не рисовать ноль. Пробелы данных позволяют перейти в явно оценочный сценарий, но не молча.
Опции новой кампании: пауза при старте, начальная скорость, политика AI difficulty, правила победы, включение консоли, ограничение видимости наблюдателя, резервирование министров. Соответствие настроек проверяется до генерации мира. Стартовый snapshot и manifest должны быть неизменяемы для replay. Если пользователь меняет дату после выбора страны, проверить, существует ли ID на новую дату, не выбирать автоматически другую нацию.
Любая версия кампании идентифицируется worldId и immutable settingsHash. Сохранения могут хранить отдельный текущий режим, так как после старта разрешена смена делегирования. Отдельные экран создания мира и экран подключения; приглашение не создает новый мир. Сервер при старте закрепляет список участников, скрытые роли и правила, ожидает подтверждения content lock. Если клиент не подтвердил, слот pending либо резервируется за ботом по заданному timeout.
В MP пользователь не может выбрать государство вне предоставленного списка даже изменив пакет. Серверный администратор видит конфликт ролей, лимиты игроков, whitelist и описание причины отказа. При reconnect сохраняется идентичность, не старый набор прав, если мандат отозван. Резервирование слота по wall-clock транспортному таймауту не зависит от симуляционного года.
Тестовая последовательность: 1955 страна A существует, 1991 A заменяется B; переключение даты делает выбранный A invalid. В лобби два человека выбирают одну роль, один получает grant; третий с другой ролью той же страны допускается только по shared-state правилам. Observer отправляет команду строительства — отказ. После загрузки save страна и дата сохранены, текущий контроллер перепроверен.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-02-G01 | 1955 A существует; в 1991 A архивирован, B существует. | Черновик выбирает A на 1955, затем дата меняется на 1991. | Выбор A invalid, пользователь явно выбирает B; новый world не создан до confirm. |
| SZ-02-G02 | Shared-state, два клиента с ролью finance, третий science. | Одновременный ReserveSeat finance, затем science. | Один finance grant, science отдельный допустимый grant, отклоненный не получает скрытые сведения. |
| SZ-02-G03 | Command mode AI economy, player defense abstract. | Игрок пытается вручную заказать завод без takeover; затем авторизованно меняет delegation. | Первый отказ; второй проходит обычный ledger, нет free goods. |
| SZ-02-G04 | Лобби требует modHash H1, клиент H2. | Hello, reserve и start. | H2 не создает world/slot grant; причина mismatch конкретна. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-02-P01: Campaign.Create

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "draft": {
    "date": "2000-02-29",
    "seed": 7,
    "country": "fixture:country",
    "mode": "Comprehensive",
    "ruleSet": "fixture:rules",
    "modLock": "fixture:lock"
  },
  "expectedHash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-02-P01-01 | `draft: CampaignDraft` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |
| SZ-02-P01-02 | `expectedHash: Hash` | digest (hex proposal) | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |

### SZ-02-P02: Lobby.ReserveSeat

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "seatId": "fixture:lobby_reserveseat_seatid_existing",
  "roles": [
    "finance"
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-02-P02-01 | `seatId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:lobby_reserveseat_seatid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-02-P02-02 | `roles: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["finance","finance"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |

### SZ-02-P03: Campaign.ApplyMode

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "mode": "Comprehensive",
  "delegated": [
    "economy"
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-02-P03-01 | `mode: Enum` | closed registry enum, case-sensitive; declared allowed values Comprehensive, Command, Statecraft, Sandbox, Observer | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |
| SZ-02-P03-02 | `delegated: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["economy","economy"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |

