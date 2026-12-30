# SZ-SPEC-37 — Консоль и читы

**Milestone:** P5/P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Remappable tilde/backtick, help/autocomplete/history, typed commands, ACL, rate limit, audit, taint achievement. Нет eval, shells, произвольных remote scripts. Bypass только явно указанных preconditions, инварианты обязательны.

## 2. Модель и абстрактные формулы

allow=parse∧known∧ACL∧policy∧range∧invariants; taint monotonic.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `ConsoleDef{name,args,capability,cheat,bypass,handler}`
- `Request{id,raw,actor,tick}`
- `Audit{id,command,actor,result,reason}`
- `CheatState{enabled,tainted,achievementsEligible}`

## 4. Состояния и инварианты

Command parsed→validated→authorized→applied/denied; taint false→true only.

Commands are registry entries, not shell strings; even admins cannot bypass numeric invariants or create orphan IDs.

## 5. Команды, проверки и UX

### SZ-37-C01 — `Console.Parse`

- Payload: `line:Text`.
- Предусловия и переход: Ограничение UTF8/length/args, typed parse.
- Граничное условие: Shell separators не исполняются.
- UI / проверяемый сценарий: money.add UKR abc→parse error.

### SZ-37-C02 — `money.add`

- Payload: `countryId:Id; amount:Money`.
- Предусловия и переход: GM/solo, checked add, explicit cheat entry.
- Граничное условие: Overflow reject, ID once.
- UI / проверяемый сценарий: Превью.

### SZ-37-C03 — `resource.add`

- Payload: `countryId:Id; resource:Id; qty:Qty`.
- Предусловия и переход: Valid warehouse и unit; tagged lot.
- Граничное условие: Capacity bypass только explicit policy.
- UI / проверяемый сценарий: 50 steel появляется один раз.

### SZ-37-C04 — `production.complete`

- Payload: `countryId:Id; queueId:Id`.
- Предусловия и переход: Cheat allowed, completion once; явно учесть bypass/materials.
- Граничное условие: Повтор завершения не выпускает дубликат.
- UI / проверяемый сценарий: Инспектор.

### SZ-37-C05 — `unit.spawn`

- Payload: `countryId:Id; templateId:Id; regionId:Id; count:u32`.
- Предусловия и переход: Typed unit and explicit cheat supply/personnel assignments.
- Граничное условие: Нет orphan lots.
- UI / проверяемый сценарий: Stock audit.

### SZ-37-C06 — `treaty.force_accept`

- Payload: `treatyId:Id`.
- Предусловия и переход: Forced signatures/ratification согласно policy; taint.
- Граничное условие: Не выдавать за исторический факт.
- UI / проверяемый сценарий: Legal preview.

## 6. Межсистемные связи

- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [26 Формирования и снабжение](26_UNITS_ORGANIZATION.md)
- [36 Sandbox и GOD-редактор](36_SANDBOX_WORLD_EDITOR.md)
- [41 C++20 core и CommandBus](41_CORE_COMMAND_BUS.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)
- [44 Dedicated server и администрирование](44_DEDICATED_SERVERS_ADMIN.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-37-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Полный исходный каталог консольных команд и проверка

| Command | Arguments | Canonical action / bypass |
|---|---|---|
| help | optional prefix | role-filtered registry, no mutation |
| country.select | country ID | choose visible view, no ACL elevation |
| money.add | country, amount | explicit delta, checked positive |
| money.set | country, amount | calculate signed delta and audit |
| build.instant | on/off | scoped duration policy; no implicit free stock |
| build.finish | country, project | once-only commissioning |
| research.instant | on/off | explicit progression bypass |
| research.unlock | country, tech | registered ref, declared prerequisite bypass |
| resource.add | country, resource, qty | unit/storage validation, tagged adjustment |
| stock.add | country, exact equipment variant, qty | valid version and lot |
| unit.spawn | country, template, region, count | explicit created personnel/assignments |
| unit.remove | unit ID | dissolve/disposal ledger |
| production.queue | country, variant, qty | ordinary queue or stated cheat |
| production.complete | country, order | single batch completion/explicit bypass |
| manpower.add | country, count | audited cohort/personnel adjustment |
| diplomacy.opinion | from, to, score | bounded directed factor |
| treaty.force_accept | treaty ID | valid revision and forced legal flags |
| country.annex | country, region | canonical legal/control transfer |
| ai.toggle | country, on/off | exclusive controller grant |
| fog.toggle | on/off | authorized sandbox view policy |
| time.pause | optional state | time control permission |
| time.speed | speed code | configured cap |
| world.save | slot name | approved persistence path |
Grammar: registry name token, whitespace separated typed args, quoted display text where allowed, stable namespace ID selectors, no shell separators, eval, scripting, filesystem path, unknown handlers. Max command bytes/arg count, UTF8 validation, numeric parsing decimal with explicit unit/range, reject NaN/inf/overflow. Bool exactly declared on/off, no truthy strings. Resolve country alias by active date only if unambiguous. Autocomplete derives from registry types and visible IDs; don't reveal unknown secret targets or privileged commands to normal player. Help examples include GDD illustrative IDs only when fixture provides them: UKR/POL aliases, demo factories/tech/units.
Cheat policy: solo toggle, multiplayer admin/GM capability scoped world/country/action; server verifies role on every command not client prompt. Each mutating handler uses shared typed bus, explicit bypass list (e.g. time/work skip) declared in command definition. No bypass of numeric/range, ownership reference integrity, idempotency, storage ledger or visibility unless specific authorized view override. If resource.add capacity policy allows creating cheat warehouse, do so as audited separate object. money.set absolute amount posts difference, never directly rewrites transaction archive. production.complete must either consume normal BOM or explicit cheat-created/reserved inputs tagged, output only once. unit.spawn creates real lot/personnel ledger assignments, not phantom equipment.
Audit fields: request ID, actor/session, timestamp/tick, parsed args redacted only secrets, command kind, authority/bypass flags, result/error, affected event IDs, before/after revision/hash. Denied commands logged and rate-limited; no change world. CheatState.enabled separate tainted flag monotonic, competitive achievement disabled on mutation, undo/reload no clear. Console history local plus audit server; user can search, edit previous command, preview destructive effects, remap open key. Avoid running multiple statements from paste; show explicit submit. Tests unauthorized remote money.add, missing country, negative qty, overflow, wrong version, duplicate completion, old role, same command ID different args, malicious path world.save, secret fog leak, instant build not producing two assets, persists taint. All commands have GUI equivalents where relevant; console not required for normal play.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-37-G01 | Normal MP user sends money.add UKR 100. | Parse then Execute. | Typed parse may succeed, ACL denied, no cash/taint mutation. |
| SZ-37-G02 | Admin permitted adds50 steel then repeats same commandId. | resource.add same payload. | One adjustment lot, audit/taint recorded once. |
| SZ-37-G03 | Queue already completed, admin production.complete. | Execute twice. | No duplicated batch output; structured already complete/cached. |
| SZ-37-G04 | Cheat world.save path traversal and unsupported shell separator. | Console.Parse/Execute. | Both reject safely, no external file or execution. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-37-P01: Console.Parse

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "line": "help"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-37-P01-01 | `line: Text` | bounded UTF8 text | MISSING_FIELD | `17` → BAD_TYPE; invalid UTF8 / over length → TEXT_LIMIT | Grammar registry parses one typed command, never shell/eval. |

### SZ-37-P02: money.add

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "countryId": "fixture:money_add_countryid_existing",
  "amount": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-37-P02-01 | `countryId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:money_add_countryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-37-P02-02 | `amount: Money` | fixed minor Money | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-37-P03: resource.add

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "countryId": "fixture:resource_add_countryid_existing",
  "resource": "fixture:resource_add_resource_existing",
  "qty": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-37-P03-01 | `countryId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:resource_add_countryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-37-P03-02 | `resource: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:resource_add_resource_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-37-P03-03 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-37-P04: production.complete

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "countryId": "fixture:production_complete_countryid_existing",
  "queueId": "fixture:production_complete_queueid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-37-P04-01 | `countryId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:production_complete_countryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-37-P04-02 | `queueId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:production_complete_queueid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-37-P05: unit.spawn

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "countryId": "fixture:unit_spawn_countryid_existing",
  "templateId": "fixture:unit_spawn_templateid_existing",
  "regionId": "fixture:unit_spawn_regionid_existing",
  "count": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-37-P05-01 | `countryId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:unit_spawn_countryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-37-P05-02 | `templateId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:unit_spawn_templateid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-37-P05-03 | `regionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:unit_spawn_regionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-37-P05-04 | `count: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | — |

### SZ-37-P06: treaty.force_accept

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "treatyId": "fixture:treaty_force_accept_treatyid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-37-P06-01 | `treatyId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:treaty_force_accept_treatyid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

