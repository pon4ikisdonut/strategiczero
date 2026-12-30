# SZ-SPEC-39 — SDK и sandbox API

**Milestone:** P5/P8 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

MVP декларативный контент; позже limited Lua, no OS/network/FFI/native plugins/wall clock. Typed intents, deterministic RNG и serializable state limits.

## 2. Модель и абстрактные формулы

budget=min(instructions,tickBudget,heapCap); stream=Hash(modId,eventId).

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Module{id,mod,apiVersion,hash,entrypoints}`
- `Context{event,visibleRefs,tick,stream,budget}`
- `ModState{id,version,typedValues}`
- `ValidationReport{errors,warnings,paths}`

## 4. Состояния и инварианты

Script registered→sandboxed→running→returned/aborted; state staged→persisted/rejected.

No time, files, OS, sockets or native plugins; budget failure cannot leave partial effects.

## 5. Команды, проверки и UX

### SZ-39-C01 — `ModSDK.DefineEvent`

- Payload: `definition:Typed`.
- Предусловия и переход: Разрешенные trigger/effect types.
- Граничное условие: Raw exectuable rejected.
- UI / проверяемый сценарий: Example pack.

### SZ-39-C02 — `ModRuntime.Invoke`

- Payload: `moduleId:Id; entrypoint:Id; context:Typed`.
- Предусловия и переход: Sandbox budget и scope, outputs typed validation.
- Граничное условие: Timeout discards invocation output.
- UI / проверяемый сценарий: Бесконечный цикл завершается.

### SZ-39-C03 — `ModRuntime.Persist`

- Payload: `modId:Id; values:Map`.
- Предусловия и переход: Whitelisted fields and size cap.
- Граничное условие: No functions/pointers.
- UI / проверяемый сценарий: Reload same typed state.

### SZ-39-C04 — `ModSDK.Migrate`

- Payload: `modId:Id; from:u32; to:u32`.
- Предусловия и переход: Deterministic staging transform.
- Граничное условие: Failure оставляет исходный save.
- UI / проверяемый сценарий: Отчет.

## 6. Межсистемные связи

- [35 События, цели и наблюдатель](35_EVENTS_VICTORY_OBSERVER.md)
- [38 Моды, манифест и schema](38_MODS_CONTENT_SCHEMA.md)
- [41 C++20 core и CommandBus](41_CORE_COMMAND_BUS.md)
- [42 Сохранения и реплеи](42_SAVE_REPLAY_MIGRATION.md)
- [46 Тесты, CI и производительность](46_TESTING_PERFORMANCE_CI.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-39-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Mod SDK, декларативные события и скриптовый sandbox

MVP моддер задает data-driven records через JSON/TOML schema; exposes validator CLI, template packs, schemas, example localized resource/recipe/event/scenario. Event trigger expression bounded AST nodes and depth, typed comparison of allowed game values, effect list typed canonical commands, no eval. Choice list references localization keys and cost preview. Missing ref invalid. Later script API may use constrained Lua if ADR accepted; no native FFI, filesystem/OS/shell/network access, system clock or arbitrary dynamic imports. Script cannot read raw mutable WorldState or secretly add command types. Host supplies immutable authorized context and deterministic PRNG for mod/event.
| API family | Allowed | Not allowed |
|---|---|---|
| view | authorized typed entity summaries | hidden opponent data, raw pointers |
| time | simulation tick from context | wall clock/timezone nondeterminism |
| RNG | bounded seeded stream | system entropy |
| effects | typed intent list | raw writes, real weapon operations |
| state | primitive typed map, bounded list | executable object/functions/pointers |
| localization | declared keys/parameters | arbitrary remote content |
| diagnostics | sanitized error codes | secrets and credentials |
Invocation limits instructions, nesting, heap bytes, output intents, per-tick budget, state size. Choose exact values from profiling ADR. Deterministic budget counts interpreted work, not elapsed time. Termination trap produces error and discards staged outputs and staged state, not half-applied command list. If handler returns multiple intended atomic operations, bus executes a validated transaction group or rejects; declared independent events explicit. Script builds context by scope/role (even bots/mod events), no omniscient access. Registry checks script hash and API version; rejected addon not active. No shell code in config.
PersistedModState version, mod namespace, typed data, content hash. Save includes per-mod schemas, RNG counters and serialized state with bounds. Migration function deterministic pure transform in staging from old version, no OS/network or side effects. If unsupported version/migration error, preserve original save and report. Missing state handled declared default or error, never silent arbitrary repair. SDK guides schema extension, stable ID convention, dependency resolution, localization placeholders, provenance and license, test harness seed/fixtures. Debug event trace only authorized local/admin context.
Tests bounded trigger nesting, unsupported opcode, forbidden access attempt, endless loop/instruction limit, memory cap, too many intents, bad output type, transaction failure no partial mutation, state serialization rejects function, RNG same seed/context, mod migration twice equal, unknown API version, script failure graceful disable/report according policy, no untrusted native binary package. CLI exit codes distinct schema/dependency/license/security/runtime, machine-readable report and human summary; scripts optional and no requirement for base game logic.
