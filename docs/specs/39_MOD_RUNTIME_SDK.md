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
