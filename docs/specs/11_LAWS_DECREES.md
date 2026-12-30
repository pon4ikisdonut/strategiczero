# SZ-SPEC-11 — Законы, указы и программы

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Draft→jurisdiction→cost→approval→budget→implementation→monitor→repeal/amend. Налоги, промышленность, приватизация, образование, энергия, медицина, соцподдержка, экология, торговля; не магические buffs.

## 2. Модель и абстрактные формулы

effect=target×completedFraction×quality; spent≤funded; effects time bounded.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `PolicyDef{id,authority,cost,effects,conflicts}`
- `Draft{id,revision,parameters,status}`
- `Program{id,law,phases,reservation,progress}`
- `Impact{id,metric,delta,expires}`

## 4. Состояния и инварианты

Draft→legalReview→approved/rejected→funded→implementing→active→amended/repealed; program may be blocked.

Approval and funding are distinct; changing budget after approval pauses only unfunded phases.

## 5. Команды, проверки и UX

### SZ-11-C01 — `Law.Draft`

- Payload: `templateId:Id; params:Map`.
- Предусловия и переход: Проверка schema и смета, ничего не применять.
- Граничное условие: Цена stale после изменения рынка.
- UI / проверяемый сценарий: Редактор; draft не меняет налог.

### SZ-11-C02 — `Law.Approve`

- Payload: `draftId:Id; voteId:Id?`.
- Предусловия и переход: Юрисдикция, hash голосования, обязательные согласия.
- Граничное условие: Изменение текста после голосования требует нового.
- UI / проверяемый сценарий: Redline; неверный hash отклонен.

### SZ-11-C03 — `Law.Fund`

- Payload: `programId:Id; amount:Money`.
- Предусловия и переход: Казначейский резерв; частичная смета допустима по фазам.
- Граничное условие: Два проекта не резервируют те же деньги.
- UI / проверяемый сценарий: Смета; reserve≤available.

### SZ-11-C04 — `Law.TickPhase`

- Payload: `programId:Id; phaseId:Id`.
- Предусловия и переход: Списание ресурсов/часов, частичный измеримый эффект.
- Граничное условие: Shortage замораживает, без бесплатного эффекта.
- UI / проверяемый сценарий: Progress; 50% работы не 100% результата.

### SZ-11-C05 — `Law.Repeal`

- Payload: `lawId:Id; instrument:Id`.
- Предусловия и переход: Прекратить будущие эффекты, вернуть неиспользованный резерв.
- Граничное условие: Потраченные средства и обязательства остаются.
- UI / проверяемый сценарий: Последствия; повтор не возвращает деньги.

## 6. Межсистемные связи

- [09 Конституция и правительство](09_GOVERNMENT_CONSTITUTION.md)
- [10 Парламент и выборы](10_PARLIAMENT_ELECTIONS.md)
- [12 Кабинет и AI-министры](12_CABINET_DELEGATION.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-11-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Библиотека законов, программ и юридическая проверка

| Template | Параметры | Издержки | Эффект и ограничения |
|---|---|---|---|
| Income tax | brackets/rate, effective date | администрирование | marginal tax, без ретроспективного эффекта |
| Industry grant | eligible sector, cap, duration | средства | грант не равно commissioned capacity |
| Nationalization | assets, compensation, date | liability | меняется owner, не location |
| Privatization | assets, valuation, buyer | платеж покупателя | нет выдуманного покупателя |
| Education | places, skill, years | здания/труд/бюджет | выпуск после завершения |
| Energy | region, infrastructure class | capacity projects | без ввода и топлива нет выпуска |
| Healthcare | cohort, service level | operating costs | capacity/demand ограничены |
| Social support | eligible group, payment schedule | appropriation | actual payment vs obligation |
| Environmental | industry classes, standard tag, deadline | compliance investment | transition period |
| Trade controls | goods, partners, exceptions | administration | active restrictions |
| Emergency | scope, expiry, review body | emergency reserve | полномочия истекают |
| R&D grant | lab/field, hours, cap | staff, budget | generic research progress |
Шаблон содержит authority action, required approvals, budget cost formula, effect targets, conflict tags, schedule, SunsetRule, RepealRule, visibility, source. Игрок может ввести название и декларативный текст, однако текст не становится исполняемым кодом, только typed clauses. Юридический валидатор проверяет rule version текущей constitution, региональную юрисдикцию, влияние на существующие инструменты, сроки, обязательные органы, совместимость с международными обязательствами. Конфликт сообщает ссылки на акты, не удаляет их silently. Стоимость и forecast имеют computedAt/revision, при изменении цены пересчитать до approve.
Финансовая проверка отдельно от юридической. Approved bill может быть unfunded; нельзя имитировать полное исполнение, пока нет средств. Программа разделена на tranches, каждая с requirements, start/due, milestones, effects, reserve IDs и status. Если первый этап выполнен на 50%, эффект ограничен его mapping; нельзя сразу применять полный national modifier. После завершения phase фиксируется irreversible expense, monitoring сравнивает target и actual с причиной. Repeal прекращает будущие фазы и освобождает только оставшиеся ресурсы, сохранит архив обязательств.
Пример: закон об изменении налога с effective 1 апреля утвержден 15 марта. До 1 апреля используются прежние правила. Финансовое ведомство видит прогноз, но March receipts не переписываются. Если новая ставка меняется после голосования, revision/hash другой, требуется approval. Образовательная программа 100 мест получает фонд только на 40 и staffing 30; active seats ≤30, реальные выпускники после периода. Политическое недовольство от невыполненных обещаний рассчитывается отдельным событием, не выдает деньги.
Команды дополнения: Law.CloneRevision(draftId,patch,expectedHash) создает новый draft; Law.Suspend(programId,instrumentId,untilTick) останавливает будущую работу; Law.Report(programId,period) формирует публичный/закрытый отчет; Law.Amend(lawId,newRevision,instrumentId) создает legal version, не заменяет архив. Форма UI отображает draft status, требуемые голоса, смету по периодам, конфликтующие clauses, список affected entities и прогноз ограничений. Tests: contradictory jurisdiction; incomplete ratification; stolen minister capability; duplicate reserve; cancel funded tranche; policy effective tick; expired emergency; rollback late validation; save midway implementation.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-11-G01 | Tax law approved Mar15 effective Apr1, base1000, old10%, new15%. | Post March and April taxable events. | 100/150 in respective periods, archive unaffected. |
| SZ-11-G02 | Draft rev1 voted; parameter modifies to rev2. | Approve using rev1 vote hash. | Rejected mismatch; no effective law. |
| SZ-11-G03 | Program target100 seats, budget40, staff30. | Fund and advance phase. | Actual ≤30; unused reserves explicit, no full buff. |
| SZ-11-G04 | Program reserve100, spent40, repeal effective now. | Repeal twice. | Future effects cease; release60 once, spent40 remains. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-11-P01: Law.Draft

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "templateId": "fixture:law_draft_templateid_existing",
  "params": {
    "schemaRef": "fixture:parameter_schema",
    "value": "fixture:allowed_value"
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-11-P01-01 | `templateId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:law_draft_templateid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-11-P01-02 | `params: Map` | bounded string-keyed object with action-specific typed values | MISSING_FIELD | `[]` → BAD_TYPE; `{"unknown":null}` → UNKNOWN_FIELD or BAD_VALUE | — |

### SZ-11-P02: Law.Approve

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "draftId": "fixture:law_approve_draftid_existing",
  "voteId": "fixture:law_approve_voteid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-11-P02-01 | `draftId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:law_approve_draftid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-11-P02-02 | `voteId: Id?` | ID ref (common contract) | optional absent/null | `fixture:law_approve_voteid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-11-P03: Law.Fund

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "programId": "fixture:law_fund_programid_existing",
  "amount": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-11-P03-01 | `programId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:law_fund_programid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-11-P03-02 | `amount: Money` | fixed minor Money | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-11-P04: Law.TickPhase

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "programId": "fixture:law_tickphase_programid_existing",
  "phaseId": "fixture:law_tickphase_phaseid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-11-P04-01 | `programId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:law_tickphase_programid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-11-P04-02 | `phaseId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:law_tickphase_phaseid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-11-P05: Law.Repeal

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "lawId": "fixture:law_repeal_lawid_existing",
  "instrument": "fixture:law_repeal_instrument_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-11-P05-01 | `lawId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:law_repeal_lawid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-11-P05-02 | `instrument: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:law_repeal_instrument_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

