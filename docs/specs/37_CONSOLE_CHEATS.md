# SZ-SPEC-37 — Консоль и читы

**Milestone:** P5/P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Remappable tilde/backtick, help/autocomplete/history, typed commands, ACL, rate limit, audit, taint achievement. Нет eval, shells, произвольных remote scripts. Bypass только явно указанных preconditions, инварианты обязательны.

## 2. Модель и абстрактные формулы

allow=parse∧known∧ACL∧policy∧range∧invariants; taint monotonic.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `ConsoleDef{name,args,capability,cheat,bypass,handler}`
- `Request{id,raw,actor,tick}`
- `Audit{id,command,actor,result,reason}`
- `CheatState{enabled,tainted,achievementsEligible}`

## 4. Состояния и инварианты

Command parsed→validated→authorized→applied/denied; taint false→true only.

Commands are registry entries, not shell strings; even admins cannot bypass numeric invariants or create orphan IDs.

## 5. Команды, проверки и UX

### SZ-37-C01 — `Console.Parse`

- Payload: `line:Text`.
- Предусловия и переход: Ограничение UTF8/length/args, typed parse.
- Граничное условие: Shell separators не исполняются.
- UI / проверяемый сценарий: money.add UKR abc→parse error.

### SZ-37-C02 — `money.add`

- Payload: `countryId:Id; amount:Money`.
- Предусловия и переход: GM/solo, checked add, explicit cheat entry.
- Граничное условие: Overflow reject, ID once.
- UI / проверяемый сценарий: Превью.

### SZ-37-C03 — `resource.add`

- Payload: `countryId:Id; resource:Id; qty:Qty`.
- Предусловия и переход: Valid warehouse и unit; tagged lot.
- Граничное условие: Capacity bypass только explicit policy.
- UI / проверяемый сценарий: 50 steel появляется один раз.

### SZ-37-C04 — `production.complete`

- Payload: `countryId:Id; queueId:Id`.
- Предусловия и переход: Cheat allowed, completion once; явно учесть bypass/materials.
- Граничное условие: Повтор завершения не выпускает дубликат.
- UI / проверяемый сценарий: Инспектор.

### SZ-37-C05 — `unit.spawn`

- Payload: `countryId:Id; templateId:Id; regionId:Id; count:u32`.
- Предусловия и переход: Typed unit and explicit cheat supply/personnel assignments.
- Граничное условие: Нет orphan lots.
- UI / проверяемый сценарий: Stock audit.

### SZ-37-C06 — `treaty.force_accept`

- Payload: `treatyId:Id`.
- Предусловия и переход: Forced signatures/ratification согласно policy; taint.
- Граничное условие: Не выдавать за исторический факт.
- UI / проверяемый сценарий: Legal preview.

## 6. Межсистемные связи

- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [26 Формирования и снабжение](26_UNITS_ORGANIZATION.md)
- [36 Sandbox и GOD-редактор](36_SANDBOX_WORLD_EDITOR.md)
- [41 C++20 core и CommandBus](41_CORE_COMMAND_BUS.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)
- [44 Dedicated server и администрирование](44_DEDICATED_SERVERS_ADMIN.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-37-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
