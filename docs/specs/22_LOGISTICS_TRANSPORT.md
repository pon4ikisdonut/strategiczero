# SZ-SPEC-22 — Транспорт и логистика

**Milestone:** P2/P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Граф road/rail/sea/air, capacity/time/cost/access, гражданские и агрегированные поставки. Не реальные оперативные маршруты атак.

## 2. Модель и абстрактные формулы

available=capacity×condition−reserved; route cost=fees+delay+reliability penalty; flow≤min edge capacity.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Node{id,region,mode,warehouse}`
- `Edge{id,from,to,mode,capacity,condition,access}`
- `Shipment{id,lots,source,dest,route,status}`
- `CapacityReservation{id,edge,period,qty}`

## 4. Состояния и инварианты

Shipment: planned→reserved→dispatched→inTransit→waiting→arrived/returned/lost; edge reservation held→used/released.

A capacity reservation is for a time period, not all future time; reroute retains already traversed history.

## 5. Команды, проверки и UX

### SZ-22-C01 — `Logistics.Quote`

- Payload: `source:Id; dest:Id; qty:Qty`.
- Предусловия и переход: Вычислить допустимый гражданский/игровой маршрут, не резервировать.
- Граничное условие: Нет пути→unknown/delayed.
- UI / проверяемый сценарий: Варианты ETA и стоимость.

### SZ-22-C02 — `Logistics.ReserveRoute`

- Payload: `quoteId:Id; shipmentId:Id`.
- Предусловия и переход: Атомарная бронь всех будущих edge periods.
- Граничное условие: Последнее ребро занято→откат предыдущих.
- UI / проверяемый сценарий: Тест orphan reservations.

### SZ-22-C03 — `Logistics.Dispatch`

- Payload: `shipmentId:Id; reserveId:Id`.
- Предусловия и переход: Склад→transit, запланировать milestones.
- Граничное условие: Нет capacity назначения→wait/reject.
- UI / проверяемый сценарий: Карточка груза.

### SZ-22-C04 — `Logistics.Reroute`

- Payload: `shipmentId:Id; quoteId:Id`.
- Предусловия и переход: Заменить будущие брони после успеха новой.
- Граничное условие: Нет пути→waiting, не teleport.
- UI / проверяемый сценарий: Показать причину задержки.

### SZ-22-C05 — `Logistics.RecordLoss`

- Payload: `shipmentId:Id; qty:Qty; eventId:Id`.
- Предусловия и переход: Абстрактное событие loss, qty≤remaining.
- Граничное условие: Повтор event idempotent.
- UI / проверяемый сценарий: 10−2=8.

## 6. Межсистемные связи

- [05 GIS и карта Земли](05_EARTH_MAP_GIS.md)
- [17 Торговля, валюта и санкции](17_TRADE_FX_SANCTIONS.md)
- [18 Инфраструктура и стройка](18_INFRASTRUCTURE_CONSTRUCTION.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [26 Формирования и снабжение](26_UNITS_ORGANIZATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-22-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Граф перевозок и распределение емкости во времени

Graph node.kind: road hub, rail terminal, civilian port, airport, warehouse, utility junction (в зависимости от transport mode); edge: directed endpoints, mode, nominal throughput unit/period, length abstraction, condition, availability windows, access policy, fee, delay band. Никакой оптимизации реальных боевых маршрутов; граф используется для гражданских и игровых агрегированных поставок. Геометрическое соседство не равно дороге. Перевалка между modes выполняется узлом с capacity и processing delay. Capacity reservations by edge, period, amount, shipmentId, state. Не бронировать одно и то же ребро на все последующие годы.
Route quote возвращает ordered segment refs, projected departure/arrival, tariff/fee, cost currency, storage capacity estimate, constraints, graphRevision, expiresTick. Cost function weights time, money, reliability выбираются policy; deterministic ties by stable ID. До reserve перепроверить every future edge period and access. Атомарная бронь: если последнее ребро unavailable, не удерживать первые; optional partial shipment only explicit. Destination receiving window и capacity должны быть согласованы, иначе waiting. Ownership cargo отдельно от transport operator. No real-time nav guidance or actual military targeting.
Пример: три последовательных ребра capacity 120,80,100 units/period, existing reservations20,30,10. Available100,50,90 → shipment max50 for same period windows. Order70 либо reject, либо authorized partial50 and outstanding20. Если later edge schedule blocked, next available window may move ETA; quote records that. Допустимый маршрут A дешевле, но slower; B дороже и faster, показывать tradeoff. Fee charged per contract milestone, не повторять при retry.
| Shipment status | Invariant | Next action |
|---|---|---|
| planned | no transit lots | reserve |
| reserved | all required future slots held | dispatch |
| inTransit | physical locator shipment | advance |
| waiting | cannot advance due to access/capacity | replan |
| rerouting | preserve past segments | commit new reservations |
| arrived | reception requires destination capacity | receipt |
| returned | valid destination back | close |
| lost | qty adjustment through ledger | claim/report |
Изменение border control/restriction/asset condition invalidates future access. At next boundary check path; completed segments remain history. Reroute must acquire replacement reservations before releasing usable old ones where possible; if route invalid and none replacement, release impossible future reservations and keep cargo in waiting location. No teleport. Loss event abstract qty≤remaining; record damaged/destroyed and insurance claim if contract, no precise military effects. Queue aging and priority prevent indefinite starvation per scenario policy.
GUI route alternatives with mode, cost, ETA range, constraints; cargo inspector displays location milestone, remaining qty, reservations, delay cause; transport network view aggregate available/reserved by period, not secret detailed routes. Tests: directed edge, disconnected island, mode transfer, duplicate dispatch, late route revision, capacity race, closed border, destination full, partial loss, repeat loss, reroute rollback, save mid-transit, conservation by physical ledger.
