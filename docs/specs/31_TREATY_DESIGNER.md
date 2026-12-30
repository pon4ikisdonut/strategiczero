# SZ-SPEC-31 — Конструктор договоров

**Milestone:** P3/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Title/ID, parties/witnesses/guarantors, public/private/secret, binding/memorandum/declaration, revisions, signature, ratification, effective/expiry, withdrawal/arbitration, monitors. Консультация, политическая assurance и коллективная оборона различны.

## 2. Модель и абстрактные формулы

feasible=typedRefs∧authority∧compatibility∧resources when due; revisionHash=canonical(parties,clauses,dates,rules).

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Treaty{id,title,legalType,parties,witnesses,guarantors,visibility,revision}`
- `Revision{id,parentHash,clauses,signaturesRequired,ratificationRules,effective,expiry,withdrawal}`
- `Clause{id,type,actors,parameters,condition,deadline,monitoring}`
- `Obligation{id,clause,debtor,beneficiary,due,status}`

## 4. Состояния и инварианты

Draft editable→validated→offer frozen→superseded/signed; clauses conditional/pending/due/fulfilled/breached.

Guarantor must explicitly accept its own obligations; witness is not automatic party.

## 5. Команды, проверки и UX

### SZ-31-C01 — `Treaty.CreateDraft`

- Payload: `title:Text; legalType:Enum; parties:Set`.
- Предусловия и переход: Страны и полномочие; создать draft.
- Граничное условие: Witness not party; declaration может быть односторонней.
- UI / проверяемый сценарий: Мастер документа.

### SZ-31-C02 — `Treaty.AddClause`

- Payload: `revisionId:Id; clauseType:Id; params:Typed`.
- Предусловия и переход: Типизированная библиотека recognition, nonaggression, border, alliance, consultation, assurance, trade, debt, tariff, joint R&D, abstract arms limitation, inspection, compensation, autonomy, arbitration, sanctions relief.
- Граничное условие: Текст не исполняется; платеж требует currency.
- UI / проверяемый сценарий: Формуляр по типу.

### SZ-31-C03 — `Treaty.SetCondition`

- Payload: `clauseId:Id; predicate:Expr; deadline:Tick`.
- Предусловия и переход: Declarative whitelist; condition создаёт obligation once.
- Граничное условие: Unknown не true.
- UI / проверяемый сценарий: Конструктор if/and/or.

### SZ-31-C04 — `Treaty.ForkRevision`

- Payload: `treatyId:Id; baseHash:Hash; patch:Typed[]`.
- Предусловия и переход: Immutable redline revision; автор, дата, причина.
- Граничное условие: Подпись старой версии не переносится.
- UI / проверяемый сценарий: Diff текста и сметы.

### SZ-31-C05 — `Treaty.Validate`

- Payload: `revisionId:Id; contextHash:Hash`.
- Предусловия и переход: Refs, срок, совместимость, юрисдикция, feasibility.
- Граничное условие: Expiry до effective отклоняется.
- UI / проверяемый сценарий: Ошибки по пунктам.

### SZ-31-C06 — `Treaty.SetVisibility`

- Payload: `revisionId:Id; audience:Set; level:Enum`.
- Предусловия и переход: Разрешенный ACL и согласие сторон.
- Граничное условие: Не передавать secret clause неучастнику.
- UI / проверяемый сценарий: Preview от лица каждой страны.

## 6. Межсистемные связи

- [17 Торговля, валюта и санкции](17_TRADE_FX_SANCTIONS.md)
- [23 Наука и технологии](23_RESEARCH_TECHNOLOGY.md)
- [28 Сдерживание и кризисы](28_STRATEGIC_DETERRENCE_CRISIS.md)
- [30 Дипломатия и отношения](30_DIPLOMACY_RELATIONS.md)
- [32 Переговоры, ратификация и соблюдение](32_NEGOTIATION_RATIFICATION.md)
- [33 Организации и союзы](33_ORGANIZATIONS_ALLIANCES.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-31-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
