# SZ-SPEC-27 — Абстрактное игровое командование

**Milestone:** P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Relocate, patrol, exercise, escort, defend, resupply, relief; агрегированное разрешение конфликтов без реальных процедур применения и оптимизации оружия или целей.

## 2. Модель и абстрактные формулы

outcome=bounded fictional kernel(readiness,roleFit,terrainCategory,supply,seed), dimensionless only.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Order{id,unit,kind,region,status,start,end}`
- `Resolution{id,orderIds,seedKey,gameOutcome}`
- `Conflict{id,participants,status,context}`

## 4. Состояния и инварианты

Order pending→accepted→active/delayed→completed/cancelled; conflict open→ceasefire→resolved.

No actual strike coordinates, targeting procedures or weapon parameters in state schema; region is a game aggregate.

## 5. Команды, проверки и UX

### SZ-27-C01 — `Command.IssueOrder`

- Payload: `unitId:Id; kind:Enum; regionId:Id`.
- Предусловия и переход: Whitelist, компетенция, игровой доступ; pending order.
- Граничное условие: Неизвестный вид отклонить; нет координат целей.
- UI / проверяемый сценарий: Карточка региона.

### SZ-27-C02 — `Command.AdvanceOrder`

- Payload: `orderId:Id; period:Period`.
- Предусловия и переход: Due event, bounded progress и supply.
- Граничное условие: Shortage→delayed.
- UI / проверяемый сценарий: Причины задержки.

### SZ-27-C03 — `Conflict.Resolve`

- Payload: `conflictId:Id; epoch:Tick`.
- Предусловия и переход: Aggregate outcome по seeded game model.
- Граничное условие: Повтор seedKey не удваивает последствия.
- UI / проверяемый сценарий: Сводка без реальной тактики.

### SZ-27-C04 — `Conflict.Cease`

- Payload: `conflictId:Id; treatyId:Id`.
- Предусловия и переход: Действующий инструмент; запрет новых conflict orders.
- Граничное условие: Не меняет title без отдельной clause.
- UI / проверяемый сценарий: Кризисная панель.

## 6. Межсистемные связи

- [06 Государства и преемственность](06_COUNTRIES_BORDERS_SUCCESSION.md)
- [22 Транспорт и логистика](22_LOGISTICS_TRANSPORT.md)
- [26 Формирования и снабжение](26_UNITS_ORGANIZATION.md)
- [28 Сдерживание и кризисы](28_STRATEGIC_DETERRENCE_CRISIS.md)
- [29 Катастрофы и восстановление](29_DISASTERS_RECONSTRUCTION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-27-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Игровое командование и ограниченный интерфейс конфликтов

Все приказы агрегированы по игровым регионам, ролям и периодам. Никаких точек удара, реального планирования применения оружия, дальностей/траекторий, оперативной последовательности действий или инженерии. Разрешение конфликта — стилизованное ядро с ограниченными game outcomes, не имитация реальных атак. Даже sandbox не вводит реальные strike targets. Пользователь может задавать только game order types: relocate, patrol, exercise, escort, defend, resupply, relief, hold/cancel. Типы выбираются whitelist, mods не добавляют оперативные реальные процедуры.
| Order | Required state | Game effect | Completion |
|---|---|---|---|
| relocate | unit active, permitted region | abstract location transition | region arrival event |
| patrol | readiness/support | generic presence index | scheduled window |
| exercise | assigned training resources | bounded training change | consumed work |
| escort | allowed civilian shipment link | abstract reliability support | linked shipment status |
| defend | legal game role and region | abstract conflict posture | cancel/end event |
| resupply | warehouse lot and logistics | assigned game supply | receipt |
| relief | humanitarian need and supplies | aid delivery/help | eligible receipt |
OrderRecord: issuer/role, unitRef, kind, regionRef, intentionTick, expectedRevision, duration/game schedule, supply reservation, status, phase, outcomeEvent, reason. No arbitrary string accepted as operational action. Unit can have one primary order unless explicit concurrent support category policy. Cancellation releases future reserve while completed events stay. Order delayed due to supply or access, no progress without required resources. Completion cannot be retried for duplicate outcome. Conflict resolution applies bounded aggregate change events to game indices, legal status and resource ledger, no exact real casualties or real targeting optimization.
A synthetic example with two fictional factions and kernel scores 0..1: varying input supply from low to adequate may change generic readiness outcome, no mapping to real damage. Test determinism using seedKey (world seed, conflict ID, simulated period, kernel version), stable participant ordering. Results expressed as abstract status bands and economic/humanitarian consequences, not actual attack steps. If ceasefire treaty effective, reject new conflicting orders and transition existing by explicit policy; no border title change unless separate effective clause. No forced war after historic war event in alternate campaign.
UI gives high-level order list, unit generic status, region legal access, estimated resource demand, constraint reasons, abstract results and links to crisis/reconstruction; no targeting view. Access fog applies before projecting opposing aggregate indicators. Tests invalid enum, wrong owner, secret data query, order while disbanded, supply shortage, race cancel/completion, same conflict resolve twice, ceasefire activation boundary, humanitarian relief receipt, replay aggregate outcomes.
