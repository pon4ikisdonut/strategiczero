# SZ-SPEC-47 — Релиз и универсальная передача

**Milestone:** P0/P8 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

P0→P8; human/AI re-inspect live repo and run tests; earliest incomplete runnable vertical slice. No docs-as-game. Source/license review, own AppID if shipping Steam, Windows/Linux release.

## 2. Модель и абстрактные формулы

ready=build∧tests∧playablePath∧saveRoundtrip∧ACL∧docs; no average of failed gates.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Milestone{id,scope,dependencies,status,evidence}`
- `Session{id,baseSHA,changes,tests,blockers,next}`
- `Candidate{id,commit,platforms,artifacts,appId,licenseReview}`

## 4. Состояния и инварианты

Milestone notStarted→inProgress→blocked/verifiedDone; ADR proposed→accepted/superseded.

Docs-only update never marks P0 complete; latest SHA read from live main, no self-referential commit hash requirement.

## 5. Команды, проверки и UX

### SZ-47-C01 — `Dev.Inspect`

- Payload: `repo:URL; branch:Id`.
- Предусловия и переход: Live status/tree/commits, read docs, existing tests.
- Граничное условие: Old SHA not current HEAD.
- UI / проверяемый сценарий: Handoff evidence.

### SZ-47-C02 — `Dev.SelectSlice`

- Payload: `milestoneId:Id; scope:Id`.
- Предусловия и переход: Earliest incomplete, runnable acceptance.
- Граничное условие: No skip to P8 without rationale.
- UI / проверяемый сценарий: Roadmap.

### SZ-47-C03 — `Dev.RecordADR`

- Payload: `decisionId:Id; choice:Text`.
- Предусловия и переход: Context, alternatives, consequence, tests.
- Граничное условие: Supersede not erase.
- UI / проверяемый сценарий: DECISIONS.

### SZ-47-C04 — `Release.Prepare`

- Payload: `commit:SHA; platforms:Set`.
- Предусловия и переход: Build/test/license/security/appID gate.
- Граничное условие: 480 only dev test.
- UI / проверяемый сценарий: Artifacts.

### SZ-47-C05 — `Dev.UpdateHandoff`

- Payload: `sessionId:Id; nextAction:Text`.
- Предусловия и переход: Actual changed paths/test output/blockers/commit.
- Граничное условие: Never invent success.
- UI / проверяемый сценарий: One next task.

## 6. Межсистемные связи

- [01 Концепция и цикл игры](01_PRODUCT_VISION.md)
- [38 Моды, манифест и schema](38_MODS_CONTENT_SCHEMA.md)
- [41 C++20 core и CommandBus](41_CORE_COMMAND_BUS.md)
- [42 Сохранения и реплеи](42_SAVE_REPLAY_MIGRATION.md)
- [45 Steamworks и Spacewar 480 test only](45_STEAMWORKS_SPACEWAR.md)
- [46 Тесты, CI и производительность](46_TESTING_PERFORMANCE_CI.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-47-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
