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

## 8. Полный конструктор договора: typed clauses и редактор

| Clause family | Structured inputs | Mechanical output | Validation failure |
|---|---|---|---|
| recognition | recognizing party, state, effective date | directed recognition fact | nonexistent entity |
| nonaggression | parties, scope, expiry, breach rule | political obligation | contradictory intervals |
| border recognition | region refs, legal actors, source | title/claim instrument | conflicting region scope |
| alliance | members, membership rules, term | obligation group | unsigned member |
| consultation | participants, topic, reply deadline | dialogue obligation | no responder |
| political assurance | issuer, beneficiary, commitments, review | political/reputation effects | automatic defense inference |
| collective defense | accepted members, fictional trigger tag, response rules | abstract game policy/aid obligation | absent guarantor consent |
| diplomatic access | territory/mission, privileges, duration | limited grant | grantor lacks authority |
| civilian trade | resource class/unit, qty, currency, price, delivery | trade contract | missing currency |
| financial aid | payer/payee, amount/currency, installments | monetary obligation | negative sum |
| tariff | class, rate, effective range | trade policy version | inconsistent date |
| joint research | labs, tech, cost/staff share | shared project rights | unavailable capacity |
| abstract arms limits | category, aggregate ceiling, dates | aggregate count restriction | negative limit |
| inspection | monitor, scope, schedule, evidence visibility | compliance report | unrestricted secret access |
| compensation | debtor, beneficiary, amount/unit, condition | obligation | unknown beneficiary |
| autonomy | region, authority, legal instrument | constitutional transition | out of jurisdiction |
| arbitration | mediator/panel, trigger, deadline, award scope | dispute state | excessive scope |
| sanctions relief | restriction IDs, trigger, review | future removal/review | missing restriction |
TreatyDraft contains id/title, language, legalType (binding treaty, political memorandum, declaration), authors, proposed parties, witnesses, guarantors, clause list and ordered grouping, visibility per revision and per clause, signature requirements, ratification rule per party, activation date/condition, expiry, amendment, withdrawal notice, survival rules, dispute procedure, evidence monitor. A witness is not automatic party; guarantor must explicitly accept exact obligations. Legal text can be authored/localized but only typed clauses affect simulation. Rule expressions permitted whitelist predicates over available game variables/events with AND/OR/NOT and comparisons, no raw code and no real weapon operations. Unknown condition defaults not triggered, condition evaluation at designated phase. Clause ID remains stable across edits when semantically same; new obligation ID keys treaty revision+clause+due recurrence. Explicit recurrence interval prevents duplicate invoices.
Cross-clause validator detects impossible time order, missing party permission, incompatible mutual grants, contradictory quantity limits, duplicate payment obligations, wrong currency/unit, undefined constitutional route, illegal secret audience, conflicting arbitration. Forecast checks anticipated affordability and capacity but not immediate charge; resources reserve only when clause due/contract requires. Preview may mark feasible now vs risk at future date. Sign hash canonical ordered content including parties, typed conditions, legal dates and applicable texts; redline versioned with base hash, author, rationale. Editing signed text creates revision and new consent; prior signatures stay with prior version.
Example fictional deal: A/B political consultation at agreed trigger; A supplies100 civilian goods by date; B pays200 money over two installments; C witness sees public summary and has no liability. Add guarantor D only after its acceptance. UI document outline, clause palette, typed parameter forms, conditional graph, legal type badge, party matrix, source/fiction labels, cross-check panel, due calendar, cost/stock forecast, redline and affected rights. Secret clauses excluded from serialized nonparticipant view, including search/index/cache. Public summary explicitly authored and permitted, not leaking exact secret quantities.
Clause lifecycle dormant → pending trigger → due → partial/fulfilled/overdue/disputed → discharged; expiry/withdrawal survival clauses explicit. Modification doesn't erase existing debt/delivery. Monitor report evidence ID, observer scope, date, confidence, result; unknown not compliant. Tests unilateral declaration vs binding treaty; assurance not defense; 3-party unanimous ratification; duplicate installment; expired condition; wrong role; conflicting clause; revision signature mismatch; secret visibility; amendment; withdrawal with surviving payment; save/load mid-edit and mid-activation. Content packs can add clause types only via schema-approved deterministic effect handlers, not arbitrary native code.
