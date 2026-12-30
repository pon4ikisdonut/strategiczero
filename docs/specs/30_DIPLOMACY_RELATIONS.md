# SZ-SPEC-30 — Дипломатия и отношения

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Направленные recognition/trust/interests/ideology/trade/reputation/grievances/obligations, embassies, conferences, aid, demands, mediation. AI не принуждается вне sandbox.

## 2. Модель и абстрактные формулы

score(A,B)=Σw(A)·factor(A,B); trust bounded with memory decay; acceptance independent.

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

Критерий готовности: проверены тесты SZ-30-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Дипломатические отношения, память и переговорные действия

Relation directed A→B: recognition status, trust, strategic interest tags, economic benefit, ideological distance, grievances, observed reputation, treaty obligations, security concerns, memory events. Separate public facts from restricted perception; bot/player view sees visible evidence and confidence, not internal hidden score by default. Factor updates with stable reason event and decay parameters. Example trust initial50, accepted trade +4, missed obligation −6, next48 before decay; other direction may differ. Opinion score weighted normalized factors, acceptance utility separate. No automatic acceptance based solely on high opinion; conflicting legal obligation or budget can reject.
| Action | Required consent/authority | Outcome |
|---|---|---|
| recognition | sender authority | directed legal/political fact |
| open mission | host/guest consent | limited access channel |
| request talks | sender foreign ministry | pending invitation |
| conference | participants agree | multi-party negotiation |
| aid request/offer | permitted authority/resources | prospective obligation |
| mediation | dispute parties or invitation | proposed compromise |
| demand/ultimatum | game diplomatic authorization | pending terms/deadline, political cost |
| policy statement | scope and visibility | public/restricted signal |
| treaty proposal | draft and party refs | immutable offer revision |
DiplomaticAction has author, recipient(s), topic, payload typed refs, visibility, deadline, status, reply refs, legal authority, event source. Deadline uses simulation UTC; pause does not consume it. Reply may accept talks, decline, ask clarification, counter draft, offer mediation, no response. Accepting discussion is not signing treaty. Ultimata game-level political cost and possible backlash, no forced real action or attack procedure; sandbox force acceptance only explicit taint. Mission access does not grant complete intelligence or all secret treaty text. Aid and trade require subsequent validated logistics/financial commands.
Trust memory uses event importance and expiry/decay, bounded aggregate; repeated facts no duplication. Reputation may be global public factor from visible obligations with evidence/confidence, not moral objective truth. Dispute record references region claim/contract clause, parties, documents, status and proposed mediation. Legal recognition not same as alliance; relation and organization separate. After succession, archive relation facts and apply explicit transfer policy.
UI relation matrix with directional indicators, evidence list and date, diplomacy inbox with deadline, mission list, public statements, multilateral conference participants, topic forms and treaty editor link. Show unavailable actions with reason jurisdiction/permission/recipient. Tests A recognizes B asymmetric; send demand without authority rejected; lost trust event duplicate; secret deal not in neutral view; invitation accepted but contract unsigned; expired action; mediation no authority to decide; high trust plus unaffordable offer rejected; save pending response.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-30-G01 | Trust A→B50, visible accepted trade+4/missed obligation−6. | Record each event, duplicate first. | 48 before decay, reverse direction separately calculated. |
| SZ-30-G02 | High trust but offer requires unaffordable payment. | Bot evaluates. | Can reject/counter; no forced acceptance. |
| SZ-30-G03 | Mediator authorized to offer compromise but not sign. | OfferMediation then attempt Treaty's Sign for party. | First allowed, second denied. |
| SZ-30-G04 | Private mission action between A/B, C neutral. | Chronicle/search/query C projection. | Secret action absent; recognition public only if allowed. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-30-P01: Diplomacy.OpenMission

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "hostId": "fixture:diplomacy_openmission_hostid_existing",
  "guestId": "fixture:diplomacy_openmission_guestid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-30-P01-01 | `hostId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:diplomacy_openmission_hostid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-30-P01-02 | `guestId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:diplomacy_openmission_guestid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-30-P02: Diplomacy.RecordFact

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "from": "fixture:diplomacy_recordfact_from_existing",
  "to": "fixture:diplomacy_recordfact_to_existing",
  "eventId": "fixture:diplomacy_recordfact_eventid_existing",
  "factor": "fixture:diplomacy_recordfact_factor_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-30-P02-01 | `from: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:diplomacy_recordfact_from_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-30-P02-02 | `to: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:diplomacy_recordfact_to_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-30-P02-03 | `eventId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:diplomacy_recordfact_eventid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-30-P02-04 | `factor: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:diplomacy_recordfact_factor_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-30-P03: Diplomacy.RequestTalk

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "recipient": "fixture:diplomacy_requesttalk_recipient_existing",
  "topics": [
    "civilian_trade"
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-30-P03-01 | `recipient: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:diplomacy_requesttalk_recipient_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-30-P03-02 | `topics: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["civilian_trade","civilian_trade"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |

### SZ-30-P04: Diplomacy.OfferMediation

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "disputeId": "fixture:diplomacy_offermediation_disputeid_existing",
  "mediatorId": "fixture:diplomacy_offermediation_mediatorid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-30-P04-01 | `disputeId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:diplomacy_offermediation_disputeid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-30-P04-02 | `mediatorId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:diplomacy_offermediation_mediatorid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

