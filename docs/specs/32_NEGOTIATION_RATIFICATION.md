# SZ-SPEC-32 — Переговоры, ратификация и соблюдение

**Milestone:** P3/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Offer→counter→sign→ratify→effective→monitor→dispute/amend/withdraw/terminate. Нарушение не удаляет обязательства. 1993–1994 Украина disarmament и Budapest Memorandum — assurance не NATO automatic defense; контрфакты явно отмечены.

## 2. Модель и абстрактные формулы

offerUtility=benefit−cost−risk+trust; compliance=fulfilled/due (n/a if 0); signed hash required.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Negotiation{id,treaty,parties,offeredRev,deadline,status}`
- `Signature{party,hash,tick}`
- `Ratification{party,instrument,status}`
- `Report{obligation,status,evidence,confidence}`
- `Dispute{id,clause,claimant,award}`

## 4. Состояния и инварианты

Negotiation active→countered→agreed/expired/withdrawn; treaty signed→ratificationPending→effective→suspended/expired/terminated.

Signed revision hash ties every ratification to exact text; disputes and outstanding payments can survive withdrawal.

## 5. Команды, проверки и UX

### SZ-32-C01 — `Negotiation.Offer`

- Payload: `revisionId:Id; recipients:Set; deadline:Tick`.
- Предусловия и переход: Зафиксировать hash предложения.
- Граничное условие: Expiry закрывает offer, не draft.
- UI / проверяемый сценарий: Входящие.

### SZ-32-C02 — `Negotiation.Counter`

- Payload: `negotiationId:Id; newRevision:Id`.
- Предусловия и переход: Действующий offer, новый redline.
- Граничное условие: Не подписывает прежнюю версию.
- UI / проверяемый сценарий: Сравнение.

### SZ-32-C03 — `Treaty.Sign`

- Payload: `hash:Hash; partyId:Id`.
- Предусловия и переход: Проверить party authority; подпись точного hash.
- Граничное условие: rev1 не считается rev2.
- UI / проверяемый сценарий: Матрица.

### SZ-32-C04 — `Treaty.Ratify`

- Payload: `treatyId:Id; instrumentId:Id`.
- Предусловия и переход: Конституционная процедура; signed hash.
- Граничное условие: Отказ парламента → not effective по правилам.
- UI / проверяемый сценарий: Календарь.

### SZ-32-C05 — `Treaty.Activate`

- Payload: `treatyId:Id; tick:Tick`.
- Предусловия и переход: Все required signatures/ratifications/date; obligations once.
- Граничное условие: Partial activation только если clause позволяет.
- UI / проверяемый сценарий: Повтор не создает второй платеж.

### SZ-32-C06 — `Treaty.SubmitReport`

- Payload: `obligationId:Id; evidence:Id; status:Enum`.
- Предусловия и переход: Инспектор и разрешенные факты; assess.
- Граничное условие: Unknown отдельно от violated.
- UI / проверяемый сценарий: Отчет.

### SZ-32-C07 — `Treaty.Withdraw`

- Payload: `treatyId:Id; partyId:Id; notice:Tick`.
- Предусловия и переход: Правило выхода и срок.
- Граничное условие: Прошлые claims сохраняются.
- UI / проверяемый сценарий: Смета последствий.

## 6. Межсистемные связи

- [10 Парламент и выборы](10_PARLIAMENT_ELECTIONS.md)
- [11 Законы, указы и программы](11_LAWS_DECREES.md)
- [28 Сдерживание и кризисы](28_STRATEGIC_DETERRENCE_CRISIS.md)
- [30 Дипломатия и отношения](30_DIPLOMACY_RELATIONS.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)
- [33 Организации и союзы](33_ORGANIZATIONS_ALLIANCES.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-32-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
