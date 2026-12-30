# SZ-SPEC-38 — Моды, манифест и schema

**Milestone:** P5 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Vanilla/mods используют один registry. mod.toml: namespace,id,semver,game/schema,dependencies/conflicts,contentHash,author/license,localization. Data packs: страны, сценарии, policies, resources, recipes, tech, equipment, units, treaties, organizations, AI, events, UI, goals.

## 2. Модель и абстрактные формулы

lock=stable topoSort(dependencies,explicit overrides); contentHash=SHA256(canonical manifest+sorted paths+file hashes).

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Manifest{id,namespace,version,gameRange,schema,dependencies,conflicts,license,author}`
- `Def{id,type,schema,fields,origin}`
- `Lock{orderedPacks,hashes,registryHash}`
- `Override{id,target,op,expectedHash}`

## 4. Состояния и инварианты

Pack detected→resolved→validated→locked→active/rejected; override pending→applied/conflicted.

A save's locked hashes are exact, not merely matching semver ranges; namespace collisions require explicit override.

## 5. Команды, проверки и UX

### SZ-38-C01 — `Mod.Scan`

- Payload: `roots:Path[]`.
- Предусловия и переход: Разрешенные локальные корни; без исполнения.
- Граничное условие: Path traversal/symlink escapes reject.
- UI / проверяемый сценарий: Менеджер.

### SZ-38-C02 — `Mod.Resolve`

- Payload: `requested:Range[]`.
- Предусловия и переход: DAG, deterministic versions, lock.
- Граничное условие: A requires B≥2, B1 fail.
- UI / проверяемый сценарий: Граф зависимостей.

### SZ-38-C03 — `Mod.Validate`

- Payload: `packId:Id`.
- Предусловия и переход: Schema, refs, range, license.
- Граничное условие: Необъявленный duplicate ID reject.
- UI / проверяемый сценарий: Отчет.

### SZ-38-C04 — `Mod.ApplyOverride`

- Payload: `overrideId:Id; targetHash:Hash`.
- Предусловия и переход: Explicit permission, expected hash; origin chain.
- Граничное условие: Конфликт без resolution блокирует.
- UI / проверяемый сценарий: Diff.

### SZ-38-C05 — `Mod.Activate`

- Payload: `lockHash:Hash`.
- Предусловия и переход: До start либо migration.
- Граничное условие: Hot remove active recipe forbidden.
- UI / проверяемый сценарий: Смена pack требует нового save context.

## 6. Межсистемные связи

- [04 Исторические данные и происхождение](04_HISTORICAL_DATA_PROVENANCE.md)
- [23 Наука и технологии](23_RESEARCH_TECHNOLOGY.md)
- [24 Конструктор техники](24_EQUIPMENT_DESIGNER.md)
- [39 SDK и sandbox API](39_MOD_RUNTIME_SDK.md)
- [42 Сохранения и реплеи](42_SAVE_REPLAY_MIGRATION.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-38-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
