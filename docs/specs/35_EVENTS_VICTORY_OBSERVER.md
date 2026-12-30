# SZ-SPEC-35 — События, цели и наблюдатель

**Milestone:** P1/P8 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

События с условиями, выборами, effects и provenance; мир без обязательного финала; цели prosperity, peace, science, diplomacy, recovery; наблюдатель read-only.

## 2. Модель и абстрактные формулы

trigger=all predicates true; goal completion=threshold sustained for duration; unknown separate.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `EventDef{id,trigger,choices,effects,visibility,cooldown,source}`
- `Instance{id,def,scope,tick,status}`
- `Goal{id,metric,threshold,duration,optional}`
- `Chronicle{id,event,refs,visibility}`

## 4. Состояния и инварианты

Event queued→visible→choicePending→applied/expired; goal inactive→tracking→met; observer attached/detached.

Chronicle preserves original source versus post-start counterfactual; observer view obeys session rules.

## 5. Команды, проверки и UX

### SZ-35-C01 — `Event.Evaluate`

- Payload: `defId:Id; scopeId:Id`.
- Предусловия и переход: Trigger и cooldown; instance once.
- Граничное условие: Unknown не true.
- UI / проверяемый сценарий: Лента.

### SZ-35-C02 — `Event.Choose`

- Payload: `instanceId:Id; choiceId:Id`.
- Предусловия и переход: Visibility, deadline, role, resources; canonical commands.
- Граничное условие: Expired explicit default; no free effect.
- UI / проверяемый сценарий: Окно выбора.

### SZ-35-C03 — `Goal.Evaluate`

- Payload: `goalId:Id; period:Period`.
- Предусловия и переход: Visible metric и coverage; optional complete.
- Граничное условие: Не заканчивать sandbox принудительно.
- UI / проверяемый сценарий: Цели.

### SZ-35-C04 — `Observer.Follow`

- Payload: `countryId:Id?; layers:Set`.
- Предусловия и переход: Read-only view; spectator policy.
- Граничное условие: Не получает command capability.
- UI / проверяемый сценарий: Observer production denied.

## 6. Межсистемные связи

- [01 Концепция и цикл игры](01_PRODUCT_VISION.md)
- [04 Исторические данные и происхождение](04_HISTORICAL_DATA_PROVENANCE.md)
- [07 Сценарии и будущее](07_SCENARIOS_FUTURE_GENERATION.md)
- [34 Боты и планирование](34_AI_BOTS.md)
- [38 Моды, манифест и schema](38_MODS_CONTENT_SCHEMA.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-35-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. События, хроника, сценарные цели и observer

EventDef: namespace ID, version, trigger declarative predicate, scope selector, eligible choices, effects typed commands, cooldown, occurrence key, source/fiction, localization, visibility, deadline, default choice rule. No raw scripts in MVP. Choice preview lists costs, affected dates, legality, and expected outcomes. When trigger unknown, don't apply unless explicit unknown rule. Occurrence key world+def+scope+epoch avoids duplicate trigger after reload or batching. Consequences only through canonical bus; if choice costs unavailable, show refusal/alternative, not free effect. Failure cannot apply only subset of intended atomic choice. Scheduled recurrence retains next due.
| Goal family | Measurement | Sustained condition |
|---|---|---|
| prosperity | real game economy/service indexes | threshold for declared period |
| science | unlocked techs, labs | achievements and maintenance |
| diplomacy | active valid agreements/recognized relations | objective scope |
| sustainable peace | bounded tension and no specified game crises | duration |
| recovery | service capacity and unmet need | target sustained |
| scenario | mod-defined safe metric | explicit optional rule |
GoalProfile can include optional score weights and visibility; display current/base/target with units and confidence. No fixed mandatory victory/end in comprehensive or sandbox. A goal may be achieved and player continues. Unknown doesn't equal failure or success. If country dissolves, goal transfer policy or observer continuation, history remains. Scenario-specific finale only if rules selected. Achievements differentiate normal and tainted campaigns; cheat flag persistent.
Chronicle immutable event summaries linked to original event IDs, actors, docs and source status. Historical pre-start entries cite sources, post-start events counterfactual. Search filters by dates/type/country/visibility. Hidden treaty info absent from unauthorized export, tooltips and indexes, not merely masked UI. Encyclopedia data entry version, applicable temporal interval, provenance and fiction; viewing a past page doesn't reload historical world. Timeline can show legal effective dates, construction and diplomacy milestones. If data no longer known, render archived summary rather than broken ID.
Observer: no action capabilities, read views according to solo/MP spectator policy, may follow country/map layer/time controls only if authorized. Multiplayer observer delay optional, cannot use reveal/debug without explicit admin/sandbox permission. Observer attaching doesn't change simulation seed or ownership. A solo player can continue as observer on defeat without forced exit. UI event feed with filters/search/pause on important event setting, choices modal, deadline and confirmation, goals panel, chronicle and encyclopedia, follow map. Tests event key idempotence, cooldown, expired choice, insufficient cost, wrong visibility, unsupported mod effect, goal threshold and duration, tainted achievements, observer command rejection, replay chronology equality.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-35-G01 | Event trigger true once in epoch, cooldown active. | Evaluate twice and reload. | One instance only, choice deadline preserved. |
| SZ-35-G02 | Choice costs50, player has40. | Event.Choose. | Denied or alternate explicit policy; no positive effect without costs. |
| SZ-35-G03 | Goal threshold met for required duration, comprehensive mode. | Close period and continue. | Goal met, no mandatory game end. |
| SZ-35-G04 | Observer view with secret event restricted to another state. | Follow country and search chronicle. | Secret excluded; observer cannot submit production. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-35-P01: Event.Evaluate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "defId": "fixture:event_evaluate_defid_existing",
  "scopeId": "fixture:event_evaluate_scopeid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-35-P01-01 | `defId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:event_evaluate_defid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-35-P01-02 | `scopeId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:event_evaluate_scopeid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-35-P02: Event.Choose

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "instanceId": "fixture:event_choose_instanceid_existing",
  "choiceId": "fixture:event_choose_choiceid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-35-P02-01 | `instanceId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:event_choose_instanceid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-35-P02-02 | `choiceId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:event_choose_choiceid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-35-P03: Goal.Evaluate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "goalId": "fixture:goal_evaluate_goalid_existing",
  "period": {
    "start": "2000-02-01",
    "end": "2000-03-01"
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-35-P03-01 | `goalId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:goal_evaluate_goalid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-35-P03-02 | `period: Period` | typed nonempty interval [start,end), declared cadence | MISSING_FIELD | `{"start":"2000-03-01","end":"2000-02-01"}` → INVALID_INTERVAL | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |

### SZ-35-P04: Observer.Follow

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "countryId": "fixture:observer_follow_countryid_existing",
  "layers": [
    "political"
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-35-P04-01 | `countryId: Id?` | ID ref (common contract) | optional absent/null | `fixture:observer_follow_countryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-35-P04-02 | `layers: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["political","political"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |

