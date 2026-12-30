# SZ-SPEC-37 — Консоль и читы

**Milestone:** P5/P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Remappable tilde/backtick, help/autocomplete/history, typed commands, ACL, rate limit, audit, taint achievement. Нет eval, shells, произвольных remote scripts. Bypass только явно указанных preconditions, инварианты обязательны.

## 2. Модель и абстрактные формулы

allow=parse∧known∧ACL∧policy∧range∧invariants; taint monotonic.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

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

Критерий готовности: все SZ-37-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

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
