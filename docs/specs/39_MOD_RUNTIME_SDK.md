# SZ-SPEC-39 — SDK и sandbox API

**Milestone:** P5/P8 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

MVP декларативный контент; позже limited Lua, no OS/network/FFI/native plugins/wall clock. Typed intents, deterministic RNG и serializable state limits.

## 2. Модель и абстрактные формулы

budget=min(instructions,tickBudget,heapCap); stream=Hash(modId,eventId).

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

Критерий готовности: проверены тесты SZ-39-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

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

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-39-G01 | Declarative event contains unsupported raw script effect. | ModSDK.DefineEvent. | Schema rejects, no execution. |
| SZ-39-G02 | Later sandbox script exceeds logical instruction budget after staged output. | Invoke. | Abort, no partial intents/state persisted. |
| SZ-39-G03 | Two contexts same mod/event/seed/counter. | Random and Persist then reload. | Deterministic values and typed state match. |
| SZ-39-G04 | Migration unsupported from schema1→4. | Migrate staging. | Failure report, original save intact. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-39-P01: ModSDK.DefineEvent

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "definition": {
    "id": "fixture:example_event",
    "trigger": {
      "metric": "fixture:availability",
      "op": "gte",
      "value": "1"
    },
    "choices": [
      {
        "id": "ack",
        "effects": []
      }
    ]
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-39-P01-01 | `definition: Typed` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |

### SZ-39-P02: ModRuntime.Invoke

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "moduleId": "fixture:modruntime_invoke_moduleid_existing",
  "entrypoint": "fixture:modruntime_invoke_entrypoint_existing",
  "context": {
    "eventId": "fixture:event",
    "tick": 1,
    "viewRef": "fixture:authorized_view",
    "budget": 100
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-39-P02-01 | `moduleId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:modruntime_invoke_moduleid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-39-P02-02 | `entrypoint: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:modruntime_invoke_entrypoint_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-39-P02-03 | `context: Typed` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |

### SZ-39-P03: ModRuntime.Persist

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "modId": "fixture:modruntime_persist_modid_existing",
  "values": {
    "counter": 1
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-39-P03-01 | `modId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:modruntime_persist_modid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-39-P03-02 | `values: Map` | bounded string-keyed object with action-specific typed values | MISSING_FIELD | `[]` → BAD_TYPE; `{"unknown":null}` → UNKNOWN_FIELD or BAD_VALUE | — |

### SZ-39-P04: ModSDK.Migrate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "modId": "fixture:modsdk_migrate_modid_existing",
  "from": 1,
  "to": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-39-P04-01 | `modId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:modsdk_migrate_modid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-39-P04-02 | `from: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | — |
| SZ-39-P04-03 | `to: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | — |

