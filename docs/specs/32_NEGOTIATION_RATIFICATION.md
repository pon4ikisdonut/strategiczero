# SZ-SPEC-32 — Переговоры, ратификация и соблюдение

**Milestone:** P3/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Offer→counter→sign→ratify→effective→monitor→dispute/amend/withdraw/terminate. Нарушение не удаляет обязательства. 1993–1994 Украина disarmament и Budapest Memorandum — assurance не NATO automatic defense; контрфакты явно отмечены.

## 2. Модель и абстрактные формулы

offerUtility=benefit−cost−risk+trust; compliance=fulfilled/due (n/a if 0); signed hash required.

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

Критерий готовности: проверены тесты SZ-32-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Многосторонние переговоры, юридические стадии и исторический сценарий

Исторически обоснованный 1993–1994 сценарий Украины, ядерного разоружения и Будапештского меморандума создается только после проверки оригинальных документов, участников, дат, юридического типа и лицензии. Меморандум — security assurances, не автоматическая коллективная оборона как отдельный юридический тип. Механика: абстрактные запасы, политические обещания, сроки агрегированного ограничения/верификации, компенсация и давление, альтернативные дипломатические решения. Никаких реальных процедур запуска, демонтажа, размещения, хранения, целей или инженерии. Не указывать точный исторический запас без источника; неподтвержденные величины unknown/estimated. Все действия после старта контрфактические.
Negotiation state: draft not offered, active offer delivered to permitted recipients, counter branch with base hash, agreed text pending signatures, signed pending national ratifications, effective partly or fully only per explicit terms, monitoring, suspended/disputed, amended, terminated/expired/withdrawn. Each party's constitutional body, signature official, deadline and required approval instrument tracked separately. Sign does not equal ratify. Ratification record binds exact signed revision, parliamentary vote or other approved instrument, date and result. Rejection leaves signed not effective according to terms. If a treaty allows partial entry, specify scopes explicitly; otherwise all required ratifications before any obligations.
Example: A/B propose consultation plus aid, C witness. A signs rev1; B counteroffers rev2 with lesser qty. A rev1 signature not accepted for rev2. C may acknowledge witness but not approve for A/B. Both sign rev2, A ratifies, B pending. Effective date reached while B pending → no obligations until condition. B ratifies; activation emits one obligation per applicable clause. Delivery60 of100 marks partial; monitor evidence permits dispute later. Withdrawal with survival clause leaves40 outstanding. Termination stops future recurrence only. Event journal traces exact hash and actor, no legal-history erasure.
Offer utility: normalize benefit, expected cost, domestic approval risk, cooperation/trust, portfolio opportunity cost, reputation and uncertainty. Agents can accept, counter, decline, request explanation, wait or mediate. Cost uncertainty prevents promises impossible in budget, but future obligation can be approved under explicit financing plan. AI no omniscient access. Redline UI shows changes in legal text and typed costs, affected party, deadlines and impact; branching counters coexist, no overwritten history. Deadline reached while paused? Simulation deadline doesn't advance during pause. Race simultaneous counters deterministic order/branches. Amendment after activation requires new approved revision and migration of outstanding obligations; don't double-create same due event.
Dispute procedure: claimant submits evidence, standing and clause checked; respondent answer/contest; if mediation agreed create proposal; arbitration panel per treaty authority produces award within permitted scope; new obligation records award; unresolved state remains. Evidence not same as final determination. Monitoring reports compliant/partial/uncertain/breached, with observer access and known facts; do not expose secret treaty conditions to unrelated players.
UI negotiation inbox, summit participants, comparison, signatures, ratification queue, effective date calendar, monitor/inspection and dispute timeline, withdraw cost preview. Acceptance tests: expired offer signature rejected; party changed rev hash; witness cannot sign as party; one parliamentary ratification missing; duplicate activation; secret clause absent in neutral serialization; two counters branch; conditional trigger fires once; partial delivery; withdrawal before effective classified refusal; outstanding debt after exit; replay/save in each legal phase.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-32-G01 | A/B sign rev2, A ratified, B pending, effective date passed. | Activate then B ratifies and Activate. | First no effect; second emits one obligation per clause. |
| SZ-32-G02 | Delivery60/100, monitor partial, arbitration initiated. | Submit report, open dispute, award. | 40 outstanding; award separate, no duplicate prior delivery. |
| SZ-32-G03 | Treaty exit notice, surviving compensation200. | Withdraw at date. | Future duties stop by rules, surviving payment remains. |
| SZ-32-G04 | Political assurance document scenario 1994, alternate branch. | View legal type and compare collective defense fixture. | Distinct obligations, historical/source label vs fictional choices; no automatic defense trigger. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-32-P01: Negotiation.Offer

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "revisionId": "fixture:negotiation_offer_revisionid_existing",
  "recipients": [
    "fixture:party_b"
  ],
  "deadline": 100
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-32-P01-01 | `revisionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:negotiation_offer_revisionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-32-P01-02 | `recipients: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["fixture:party_b","fixture:party_b"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |
| SZ-32-P01-03 | `deadline: Tick` | Tick exact integral value; max 9223372036854775807; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 9223372036854775808 → OVERFLOW/RANGE | Deadline/target/event time checked against simulation UTC and phase, not wall time. |

### SZ-32-P02: Negotiation.Counter

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "negotiationId": "fixture:negotiation_counter_negotiationid_existing",
  "newRevision": "fixture:negotiation_counter_newrevision_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-32-P02-01 | `negotiationId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:negotiation_counter_negotiationid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-32-P02-02 | `newRevision: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:negotiation_counter_newrevision_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-32-P03: Treaty.Sign

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "hash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "partyId": "fixture:treaty_sign_partyid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-32-P03-01 | `hash: Hash` | digest (hex proposal) | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |
| SZ-32-P03-02 | `partyId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:treaty_sign_partyid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-32-P04: Treaty.Ratify

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "treatyId": "fixture:treaty_ratify_treatyid_existing",
  "instrumentId": "fixture:treaty_ratify_instrumentid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-32-P04-01 | `treatyId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:treaty_ratify_treatyid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-32-P04-02 | `instrumentId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:treaty_ratify_instrumentid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-32-P05: Treaty.Activate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "treatyId": "fixture:treaty_activate_treatyid_existing",
  "tick": 100
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-32-P05-01 | `treatyId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:treaty_activate_treatyid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-32-P05-02 | `tick: Tick` | Tick exact integral value; max 9223372036854775807; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 9223372036854775808 → OVERFLOW/RANGE | Deadline/target/event time checked against simulation UTC and phase, not wall time. |

### SZ-32-P06: Treaty.SubmitReport

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "obligationId": "fixture:treaty_submitreport_obligationid_existing",
  "evidence": "fixture:treaty_submitreport_evidence_existing",
  "status": "fulfilled"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-32-P06-01 | `obligationId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:treaty_submitreport_obligationid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-32-P06-02 | `evidence: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:treaty_submitreport_evidence_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-32-P06-03 | `status: Enum` | closed registry enum, case-sensitive; declared allowed values fulfilled, partial, uncertain, breached | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |

### SZ-32-P07: Treaty.Withdraw

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "treatyId": "fixture:treaty_withdraw_treatyid_existing",
  "partyId": "fixture:treaty_withdraw_partyid_existing",
  "notice": 100
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-32-P07-01 | `treatyId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:treaty_withdraw_treatyid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-32-P07-02 | `partyId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:treaty_withdraw_partyid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-32-P07-03 | `notice: Tick` | Tick exact integral value; max 9223372036854775807; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 9223372036854775808 → OVERFLOW/RANGE | Deadline/target/event time checked against simulation UTC and phase, not wall time. |

