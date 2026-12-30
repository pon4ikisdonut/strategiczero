# SZ-SPEC-30 — Дипломатия и отношения

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Направленные recognition/trust/interests/ideology/trade/reputation/grievances/obligations, embassies, conferences, aid, demands, mediation. AI не принуждается вне sandbox.

## 2. Модель и абстрактные формулы

score(A,B)=Σw(A)·factor(A,B); trust bounded with memory decay; acceptance independent.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Relation{from,to,recognition,trust,grievances,interests}`
- `Mission{id,host,guest,status}`
- `DiplomaticAction{id,sender,recipient,kind,visibility,status}`

## 4. Состояния и инварианты

Diplomatic action draft→sent→accepted/declined/expired; mission proposed→open/suspended/closed.

Observation confidence may decay; relations can diverge because each actor assigns different weights.

## 5. Команды, проверки и UX

### SZ-30-C01 — `Diplomacy.OpenMission`

- Payload: `hostId:Id; guestId:Id`.
- Предусловия и переход: Согласие и правовой доступ.
- Граничное условие: Не дает автоматически secret intel.
- UI / проверяемый сценарий: Список посольств.

### SZ-30-C02 — `Diplomacy.RecordFact`

- Payload: `from:Id; to:Id; eventId:Id; factor:Id`.
- Предусловия и переход: Наблюдаемое событие, update memory once.
- Граничное условие: A→B асимметрично.
- UI / проверяемый сценарий: Tooltip причин.

### SZ-30-C03 — `Diplomacy.RequestTalk`

- Payload: `recipient:Id; topics:Set`.
- Предусловия и переход: Полномочия, предложение и deadline.
- Граничное условие: Отказ не равен войне.
- UI / проверяемый сценарий: Окно диалога.

### SZ-30-C04 — `Diplomacy.OfferMediation`

- Payload: `disputeId:Id; mediatorId:Id`.
- Предусловия и переход: Допустимое предложение, согласие сторон.
- Граничное условие: Посредник не принимает за стороны.
- UI / проверяемый сценарий: Компромисс.

## 6. Межсистемные связи

- [06 Государства и преемственность](06_COUNTRIES_BORDERS_SUCCESSION.md)
- [09 Конституция и правительство](09_GOVERNMENT_CONSTITUTION.md)
- [17 Торговля, валюта и санкции](17_TRADE_FX_SANCTIONS.md)
- [28 Сдерживание и кризисы](28_STRATEGIC_DETERRENCE_CRISIS.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)
- [32 Переговоры, ратификация и соблюдение](32_NEGOTIATION_RATIFICATION.md)
- [33 Организации и союзы](33_ORGANIZATIONS_ALLIANCES.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-30-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
