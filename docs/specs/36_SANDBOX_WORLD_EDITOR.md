# SZ-SPEC-36 — Sandbox и GOD-редактор

**Milestone:** P5 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Редактирование borders, leaders, treaties, stock, tech, economy, time, AI, victory; typed patches, audit, taint, explicit undo; нет raw script.

## 2. Модель и абстрактные формулы

valid=schema∧invariants∧permission; undo=compensating transaction on expected revision.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `EditorSession{id,actor,scope,baseRev}`
- `Patch{id,ops,reason,previewHash}`
- `Audit{id,event,before,after,actor}`
- `UndoToken{id,patch,expectedRev,expiry}`

## 4. Состояния и инварианты

Edit session open→previewed→committed/invalidated→closed; undo token valid/expired/conflicted.

A destructive mass edit requires explicit preview and expected revision; never reconstruct missing data silently.

## 5. Команды, проверки и UX

### SZ-36-C01 — `Sandbox.Open`

- Payload: `scope:Set; reason:Text`.
- Предусловия и переход: Solo cheat или GM ACL.
- Граничное условие: Обычный игрок не получает token.
- UI / проверяемый сценарий: Редактор.

### SZ-36-C02 — `Sandbox.Preview`

- Payload: `sessionId:Id; patch:Typed[]`.
- Предусловия и переход: Dry-run; validation и diff.
- Граничное условие: Не меняет hash.
- UI / проверяемый сценарий: Before/after.

### SZ-36-C03 — `Sandbox.Apply`

- Payload: `previewHash:Hash; expectedRev:u64`.
- Предусловия и переход: Актуальный превью, атомарная patch, audit+taint.
- Граничное условие: Stale reject all.
- UI / проверяемый сценарий: Подтверждение.

### SZ-36-C04 — `Sandbox.Undo`

- Payload: `tokenId:Id; expectedRev:u64`.
- Предусловия и переход: Нет конфликтующих зависимых событий; inverse valid.
- Граничное условие: Не стирает taint, нельзя отменить чужую уже использованную поставку.
- UI / проверяемый сценарий: Undo log.

## 6. Межсистемные связи

- [06 Государства и преемственность](06_COUNTRIES_BORDERS_SUCCESSION.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)
- [37 Консоль и читы](37_CONSOLE_CHEATS.md)
- [41 C++20 core и CommandBus](41_CORE_COMMAND_BUS.md)
- [42 Сохранения и реплеи](42_SAVE_REPLAY_MIGRATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-36-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Редактор мира, транзакционный preview и undo

EditorSession includes actor, role grant, worldId, scope list, baseRevision, expires, editMode, reason. Supported typed patch families: country/region legal status, government office/regime, stocks/currency, research/design unlock, factory/project state, treaty/organization, AI settings, calendar/scenario, visibility, victory rules. All use canonical handlers with explicit cheat exceptions and audit; no unrestricted pointer writes, raw code or shell. Editing real-world historical facts does not change archival source records; creates counterfactual override with fiction/edited provenance.
| Patch family | Canonical dependency | Preview invariant |
|---|---|---|
| territory | succession/title/control | country and region refs valid |
| treasury | monetary adjustment | balanced ledger, checked range |
| goods | inventory create/transfer | qty, unit, storage, unique location |
| research | unlock policy | tech ref and version |
| factory | construction/commissioning | site uniqueness and recipe refs |
| unit | assemble/dissolve | personnel/equipment accounting |
| treaty | revision/legal state | party refs and exact hash |
| AI | exclusive seat/controller | no role conflicts |
| time | clock/scenario rule | no invalid scheduler state |
| rule/goal | campaign profile | compatible current session |
Preview runs against immutable base snapshot in staging. Return normalized operations, expectedRevision, before/after domain summary, affected entity IDs, invariants, warnings, estimated costs and irreversible effects, authorization scope; hash binds exact patch+base. Apply only if current authoritative revision matches or explicit re-preview. Multi-op patch atomic unless user explicitly chooses independent chunks, with report per chunk and no silent partial application. Denied patch leaves no changed state or taint except audit denied attempt. Successful mutating sandbox marks edited/cheated monotonic and disables competitive achievements. Undo uses compensating command with dependency checks; cannot erase history or rollback other people's accepted actions. Expired/invalid undo token gives reason. Example transfer region and warehouse owner together, preserve lot location/qty. Reverse only if no downstream delivery/consumption or conflict. Otherwise create new explicit settlement rather than time travel.
Mass edits bounded number of operations and preview, no arbitrary filesystem access or server secrets. Role enforcement in multiplayer GM only; scope may limit country/domains; no normal client sends editing token to acquire rights. Export scenario strips private negotiated clauses/credentials and records license/provenance, content version and seed; data-only safe defaults. Import as new scenario pack, not replace live save. Mods validate before activation. UI editor multiselect, field types, diff view, errors by operation, explicit confirmation with irreversible effects, timed grant, revision indicator, history/audit, save/export. Tests stale preview, unauthorized scope, orphan region control, negative stock, bad code-like input, mass patch atomic failure, concurrent normal transaction, undo conflict, taint persists and exported public pack lacks secret fields.
