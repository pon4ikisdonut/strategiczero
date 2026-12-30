# SZ-SPEC-23 — Наука и технологии

**Milestone:** P3/P4/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

DAG с prerequisites, лабораториями, инженерами, tech license, индустриальной готовностью; вычисления, медицина, энергетика, материалы, агро, космос и абстрактная доктрина. Год не unlock.

## 2. Модель и абстрактные формулы

progress=min(remaining,hours×quality×readiness); prerequisites all unlocked.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Tech{id,era,field,prereqs,cost,unlocks,fiction}`
- `Research{id,tech,lab,hours,progress,status}`
- `Lab{id,location,fields,capacity}`
- `License{id,grantor,grantee,scope,expiry}`

## 4. Состояния и инварианты

Tech locked→available→researching→unlocked; project active/paused/completed/cancelled; license active/expired/revoked.

Research completion doesn't grant manufacturing line, inventory, personnel or legal export rights.

## 5. Команды, проверки и UX

### SZ-23-C01 — `Research.ValidateGraph`

- Payload: `packHash:Hash`.
- Предусловия и переход: Стабильная topo sort; циклы и refs.
- Граничное условие: A→B→A reject.
- UI / проверяемый сценарий: Визуализация дерева.

### SZ-23-C02 — `Research.Start`

- Payload: `techId:Id; labId:Id`.
- Предусловия и переход: Prereqs, часы, бюджет и lab capacity.
- Граничное условие: Будущая дата не unlock все.
- UI / проверяемый сценарий: Очередь.

### SZ-23-C03 — `Research.Advance`

- Payload: `projectId:Id; period:Period; hours:Qty`.
- Предусловия и переход: Списание часов/средств; progress.
- Граничное условие: Завершенный проект не накапливает очки.
- UI / проверяемый сценарий: Факторы прогресса.

### SZ-23-C04 — `Research.Complete`

- Payload: `projectId:Id; eventId:Id`.
- Предусловия и переход: Порог; unlock technology, не equipment.
- Граничное условие: Повтор не создает outputs.
- UI / проверяемый сценарий: Уведомление.

### SZ-23-C05 — `Research.GrantLicense`

- Payload: `grantee:Id; scope:Id; treatyId:Id`.
- Предусловия и переход: Действующий контракт; ограниченное право.
- Граничное условие: Expiry не удаляет старые лоты.
- UI / проверяемый сценарий: Панель лицензий.

## 6. Межсистемные связи

- [07 Сценарии и будущее](07_SCENARIOS_FUTURE_GENERATION.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [15 Труд, образование и кадры](15_LABOR_EDUCATION.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [24 Конструктор техники](24_EQUIPMENT_DESIGNER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-23-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
