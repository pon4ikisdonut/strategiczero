# SZ-SPEC-28 — Сдерживание и кризисы

**Milestone:** P4/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Агрегированный условный stock, политический сигнал, бюджет, doctrine tag, confidence; никаких реальных процедур запуска, выбора целей, траекторий, эффекта поражения или инженерии.

## 2. Модель и абстрактные формулы

T'=clamp(T+Σ fictionalEventWeights−diplomacyRelief,0,100); perceivedRisk bounded game index.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Deterrence{country,abstractStock,policyTag,readinessBand,budget}`
- `Crisis{id,parties,tension,status,channels}`
- `Signal{id,source,visibility,tag,confidence}`
- `Commitment{id,treaty,aggregateLimit,schedule}`

## 4. Состояния и инварианты

Crisis latent→elevated→dialogue/de-escalation→resolved; signal public/restricted/retracted; inspection unknown/compliant/violation.

Political assurance is a distinct legal tag; no real attack mechanism attached to changes in readiness.

## 5. Команды, проверки и UX

### SZ-28-C01 — `Deterrence.SetPolicy`

- Payload: `countryId:Id; tag:Id; lawId:Id`.
- Предусловия и переход: Допустимый абстрактный тег и власть.
- Граничное условие: Политика не создает запас.
- UI / проверяемый сценарий: Кризисный центр.

### SZ-28-C02 — `Deterrence.AdjustAggregate`

- Payload: `countryId:Id; delta:Qty; cause:Id`.
- Предусловия и переход: Игровая транзакция или договорное ограничение.
- Граничное условие: Нельзя отрицательный агрегат; нет реальной спецификации.
- UI / проверяемый сценарий: Запас меняется один раз.

### SZ-28-C03 — `Crisis.PublishSignal`

- Payload: `crisisId:Id; tag:Id; visibility:Enum`.
- Предусловия и переход: Сигнал из библиотеки, ACL.
- Граничное условие: Секретный сигнал не отправлять всем.
- UI / проверяемый сценарий: Лента сигналов.

### SZ-28-C04 — `Crisis.OpenChannel`

- Payload: `crisisId:Id; counterpart:Id`.
- Предусловия и переход: Предложение консультации.
- Граничное условие: Бот может отказать; signal не гарантирует de-escalation.
- UI / проверяемый сценарий: Диалог.

### SZ-28-C05 — `Deterrence.Verify`

- Payload: `commitmentId:Id; reportId:Id`.
- Предусловия и переход: Агрегированная проверка, known/uncertain/breach.
- Граничное условие: Unknown не compliance.
- UI / проверяемый сценарий: Таблица.

## 6. Межсистемные связи

- [26 Формирования и снабжение](26_UNITS_ORGANIZATION.md)
- [27 Абстрактное игровое командование](27_ABSTRACT_MILITARY_COMMAND.md)
- [29 Катастрофы и восстановление](29_DISASTERS_RECONSTRUCTION.md)
- [30 Дипломатия и отношения](30_DIPLOMACY_RELATIONS.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)
- [32 Переговоры, ратификация и соблюдение](32_NEGOTIATION_RATIFICATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-28-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Стратегические политические индексы, кризисы и verification

Deterrence record country, abstract holdings/category count, budget obligation, doctrine tag, generic readiness band, observed confidence, source/fiction. Нет индивидуальных реальных платформ, координат целей, расчетов поражения, процедур активации/запуска, инженерии оружия. Стратегический слой политико-экономический: санкции, дисармамент, security dialogue, tension, uncertainty и diplomatic channels. Никакой схемы реального ядерного удара. Кризисы могут возникать из нарушенных обязательств, ошибочных сигналов, abstract exercises, дипломатических споров, trade shock; исход моделируется безопасным game outcome tag.
| State | Explanation | Available political actions |
|---|---|---|
| latent | unresolved concern | consult, negotiate |
| elevated | tension increased | direct dialogue, mediation |
| active dialogue | channel established | proposal, verification |
| de-escalating | agreed measures pending | monitor commitments |
| resolved | stable disposition | archive and rebuild |
Signal visibleTo set, declared policy tag, timestamp, confidence. Perception of other country uses observed facts, no omniscient stock counts unless game setting authorizes. Uncertainty separate from actual world aggregate. Tension clamp0..100 with eventWeights from fictional balance config, diplomacyRelief from accepted actions; sending request not automatic relief. Political commitment not guarantee success. Example T=60, fictional event+8, accepted dialogue relief5→63; cap prevents>100. No claim of real-war probability. Crisis effects economic/diplomatic/humanitarian high-level.
DisarmamentCommitment fields treatyRef, party, abstract aggregate scope, ceiling, timeline, compensation obligation, verification access, report frequency, evidence status and expiry. Reductions use audited aggregate state adjustments once, not actual disposal procedures. Inspection determines compliant/partial/unknown/breached based on authorized aggregate reports and schedule; missing evidence unknown. Political assurances distinct from collective defense obligations. 1993–1994 historical scenario references source documents and clearly marks alternate decisions. Do not supply real deployment, storage or weapon specs. Conditions may trigger consultations, sanctions reviews, compensation, mediation; no executable real military command.
GUI crisis room: global tension + bilateral relations, event timeline with visible sources/confidence, open channels, obligations monitor, policy alternatives and projected political/cost effect. De-escalation paths accessible even during high tension and after disaster. Tests stock cannot negative, repeated commitment event once, observer cannot see secret signal, report incomplete→unknown, treaty expires with outstanding compensation, wrong monitor scope, tension bounds, replay equal, catastrophe does not end game, post-crisis recovery tasks remain.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-28-G01 | Tension60, fictional signal+8, accepted dialog relief5. | Apply events in order. | Tension63 bounded; mere invitation not counted twice. |
| SZ-28-G02 | Private signal visible A/B only; C observer. | Query crisis via UI and network. | C receives public allowed summary only, signal payload absent. |
| SZ-28-G03 | Aggregate holdings10, obligation reduce by3, report incomplete. | Adjust once then Verify. | Aggregate7; assessment unknown/partial not automatically compliant. |
| SZ-28-G04 | Treaty assurance tag, tension elevated; no binding defense clause. | Evaluate obligations. | Consultation/political effects only; no automatic defensive action. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-28-P01: Deterrence.SetPolicy

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "countryId": "fixture:deterrence_setpolicy_countryid_existing",
  "tag": "fixture:deterrence_setpolicy_tag_existing",
  "lawId": "fixture:deterrence_setpolicy_lawid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-28-P01-01 | `countryId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:deterrence_setpolicy_countryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-28-P01-02 | `tag: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:deterrence_setpolicy_tag_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-28-P01-03 | `lawId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:deterrence_setpolicy_lawid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-28-P02: Deterrence.AdjustAggregate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "countryId": "fixture:deterrence_adjustaggregate_countryid_existing",
  "delta": "-2",
  "cause": "fixture:deterrence_adjustaggregate_cause_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-28-P02-01 | `countryId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:deterrence_adjustaggregate_countryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-28-P02-02 | `delta: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; adjustment beyond available → INVARIANT_VIOLATION | — |
| SZ-28-P02-03 | `cause: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:deterrence_adjustaggregate_cause_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-28-P03: Crisis.PublishSignal

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "crisisId": "fixture:crisis_publishsignal_crisisid_existing",
  "tag": "fixture:crisis_publishsignal_tag_existing",
  "visibility": "public"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-28-P03-01 | `crisisId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:crisis_publishsignal_crisisid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-28-P03-02 | `tag: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:crisis_publishsignal_tag_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-28-P03-03 | `visibility: Enum` | closed registry enum, case-sensitive; declared allowed values public, restricted | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |

### SZ-28-P04: Crisis.OpenChannel

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "crisisId": "fixture:crisis_openchannel_crisisid_existing",
  "counterpart": "fixture:crisis_openchannel_counterpart_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-28-P04-01 | `crisisId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:crisis_openchannel_crisisid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-28-P04-02 | `counterpart: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:crisis_openchannel_counterpart_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-28-P05: Deterrence.Verify

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "commitmentId": "fixture:deterrence_verify_commitmentid_existing",
  "reportId": "fixture:deterrence_verify_reportid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-28-P05-01 | `commitmentId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:deterrence_verify_commitmentid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-28-P05-02 | `reportId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:deterrence_verify_reportid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

