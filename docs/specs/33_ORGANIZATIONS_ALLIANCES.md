# SZ-SPEC-33 — Организации и союзы

**Milestone:** P3/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Устав, штаб-квартира, членство, admission/expulsion, голоса/veto, взносы, институты, исследование, общий рынок/валюта, арбитраж.

## 2. Модель и абстрактные формулы

weightedYes=Σ eligible yes weights; quorum and veto separately; fund=dues+grants−spent.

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

Критерий готовности: проверены тесты SZ-33-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Организации, уставы, общие рынки и институты

Organization charter typed structure: founding parties, legal status, headquarters and access, admission/withdrawal/expulsion, member types (full, associate, observer), vote weights and eligibility, quorum/threshold/veto per motion type, rotating leadership/offices, dues formula and currency, common funds, shared policy scope, dispute rules and sunset. Membership has country and effective interval, status, rights, outstanding dues and signed charter version. Charter amendment new approved version; prior votes remain immutable. Country may belong to multiple organizations but compatibility constraints explicit; no magical common legal regime.
| Motion class | Inputs | Outcome |
|---|---|---|
| admission | applicant, requirements, consent | new membership |
| suspension/expulsion | member, instrument, procedure | limited rights/exit |
| budget | contribution schedule, appropriation | organization fund |
| common project | scope, funds, participant shares | research/aid/market infrastructure |
| dispute | parties, authority, evidence | mediation/award |
| charter amendment | new revision, threshold | versioned charter |
| policy coordination | member scope, legal authority | defined future measures |
| political assurance/security consultation | abstract clause tags | game political commitments |
Weighted voting uses eligibility snapshot at ballot opening or declared charter policy. Example three members weights3,2,1, total6, 2/3 threshold=4; yes3+1=4 passes threshold if quorum met and no authorized veto. Veto separate right and type, not universal for every member. Abstain/absent separate. Admission request cannot create voting rights until effective membership. Exit date changes future eligibility, not historic records. Dues owed before exit remain unless explicit clause. Observers receive public/authorized views, not votes.
Fund is separate account/currency, inflow from accepted dues/grants; expenditure requires motion and reserve. National appropriations cannot be spent simply by organization without valid contribution. Common currency/market optional institution: define currency ID, FX/clearing, eligible trade scope, common tariff rule, membership eligibility, transition plan; can't merge cash balances on membership automatically. Joint research allocates labs/work/cost shares and rights through canonical research system. Collective defense obligation is explicit fictional legal tag, no real military operations. Shared treaty and organization membership independent: exiting one doesn't silently invalidate all bilateral agreements.
Headquarters relocation through valid resolution and host consent; no ownership transfer by default. Dissolution settlement allocates assets, unpaid debts, archive, pending motions; not disappear balances. Bots propose and join organizations using same treaty/utility models and bounded information. UI institution directory, charter designer, membership applications, vote panel with threshold/veto, dues invoice/payment, shared projects, legal/fund inspector, exit preview. Tests failed quorum despite majority, unauthorized veto, repeated dues invoice, defaulted dues, member exit mid-vote according rule, shared project insufficient funds, common currency not duplicated, dissolution settlement, secret motion permissions.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-33-G01 | Members weights3,2,1, yes3+1, threshold4, no veto. | Org.Vote then close. | Threshold met, quorum checked separately; outcome accepted if both. |
| SZ-33-G02 | Member with veto scope only charter amendment. | Veto ordinary budget. | Denied scope; normal votes counted. |
| SZ-33-G03 | Fund balance50, approved project amount70. | FundProgram. | Budget insufficiency, no national cash silently transferred. |
| SZ-33-G04 | Member owes dues20 before effective exit. | EndMembership then view invoice. | Rights end on date, dues remain unless explicit cancel clause. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-33-P01: Org.Create

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "charterHash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "founders": [
    "fixture:party_a",
    "fixture:party_b"
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-33-P01-01 | `charterHash: Hash` | digest (hex proposal) | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |
| SZ-33-P01-02 | `founders: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["fixture:party_a","fixture:party_a"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |

### SZ-33-P02: Org.Apply

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "orgId": "fixture:org_apply_orgid_existing",
  "countryId": "fixture:org_apply_countryid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-33-P02-01 | `orgId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:org_apply_orgid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-33-P02-02 | `countryId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:org_apply_countryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-33-P03: Org.Vote

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "motionId": "fixture:org_vote_motionid_existing",
  "memberId": "fixture:org_vote_memberid_existing",
  "choice": "yes"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-33-P03-01 | `motionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:org_vote_motionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-33-P03-02 | `memberId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:org_vote_memberid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-33-P03-03 | `choice: Enum` | closed registry enum, case-sensitive; declared allowed values yes, no, abstain, veto | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |

### SZ-33-P04: Org.AssessDues

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "orgId": "fixture:org_assessdues_orgid_existing",
  "period": {
    "start": "2000-02-01",
    "end": "2000-03-01"
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-33-P04-01 | `orgId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:org_assessdues_orgid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-33-P04-02 | `period: Period` | typed nonempty interval [start,end), declared cadence | MISSING_FIELD | `{"start":"2000-03-01","end":"2000-02-01"}` → INVALID_INTERVAL | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |

### SZ-33-P05: Org.EndMembership

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "memberId": "fixture:org_endmembership_memberid_existing",
  "instrumentId": "fixture:org_endmembership_instrumentid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-33-P05-01 | `memberId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:org_endmembership_memberid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-33-P05-02 | `instrumentId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:org_endmembership_instrumentid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

