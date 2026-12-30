# SZ-SPEC-33 — Организации и союзы

**Milestone:** P3/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Устав, штаб-квартира, членство, admission/expulsion, голоса/veto, взносы, институты, исследование, общий рынок/валюта, арбитраж.

## 2. Модель и абстрактные формулы

weightedYes=Σ eligible yes weights; quorum and veto separately; fund=dues+grants−spent.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Organization{id,name,charter,hq,status}`
- `Membership{id,org,country,role,status,dues}`
- `Motion{id,agenda,rule,ballot,status}`
- `Fund{id,currency,account}`

## 4. Состояния и инварианты

Organization proposed→chartered→active→dissolved; membership application→admitted→active→suspended/withdrawn/expelled.

Dues owed before exit remain unless charter cancels them; votes record membership eligibility at ballot time.

## 5. Команды, проверки и UX

### SZ-33-C01 — `Org.Create`

- Payload: `charterHash:Hash; founders:Set`.
- Предусловия и переход: Согласованный устав, создать org и отдельный счет.
- Граничное условие: Не объединять казны стран.
- UI / проверяемый сценарий: Мастер устава.

### SZ-33-C02 — `Org.Apply`

- Payload: `orgId:Id; countryId:Id`.
- Предусловия и переход: Admission rules, pending.
- Граничное условие: Дубликат active application запрет.
- UI / проверяемый сценарий: Заявки.

### SZ-33-C03 — `Org.Vote`

- Payload: `motionId:Id; memberId:Id; choice:Enum`.
- Предусловия и переход: Активный eligible member; вес зафиксирован.
- Граничное условие: Veto только уполномоченных.
- UI / проверяемый сценарий: Таблица.

### SZ-33-C04 — `Org.AssessDues`

- Payload: `orgId:Id; period:Period`.
- Предусловия и переход: Создать invoices один раз.
- Граничное условие: Просрочка не удаляет страну.
- UI / проверяемый сценарий: Бюджет.

### SZ-33-C05 — `Org.EndMembership`

- Payload: `memberId:Id; instrumentId:Id`.
- Предусловия и переход: Уставная процедура, завершить права с даты.
- Граничное условие: Старые votes и obligations остаются.
- UI / проверяемый сценарий: История.

## 6. Межсистемные связи

- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [17 Торговля, валюта и санкции](17_TRADE_FX_SANCTIONS.md)
- [30 Дипломатия и отношения](30_DIPLOMACY_RELATIONS.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)
- [32 Переговоры, ратификация и соблюдение](32_NEGOTIATION_RATIFICATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-33-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
