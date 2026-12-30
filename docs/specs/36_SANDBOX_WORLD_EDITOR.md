# SZ-SPEC-36 — Sandbox и GOD-редактор

**Milestone:** P5 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Редактирование borders, leaders, treaties, stock, tech, economy, time, AI, victory; typed patches, audit, taint, explicit undo; нет raw script.

## 2. Модель и абстрактные формулы

valid=schema∧invariants∧permission; undo=compensating transaction on expected revision.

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

Критерий готовности: проверены тесты SZ-36-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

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

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-36-G01 | Preview patch adjusts treasury and moves warehouse to valid region; baseRev R. | Other command commits R+1, then Apply preview R. | Stale reject all; user gets re-preview. |
| SZ-36-G02 | Mass edit includes valid tax factor and invalid negative stock. | Sandbox.Preview and Apply. | Invalid entire atomic patch; cash/stock unchanged. |
| SZ-36-G03 | Successful cheat transfer, undo before downstream dependencies. | Undo. | Compensating event restores ownership, audit/taint unchanged. |
| SZ-36-G04 | Undo attempted after goods consumed by another accepted transaction. | Sandbox.Undo. | Conflict, no teleport or duplication. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-36-P01: Sandbox.Open

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "scope": [
    "inventory"
  ],
  "reason": "fixture review reason"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-36-P01-01 | `scope: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["inventory","inventory"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |
| SZ-36-P01-02 | `reason: Text` | bounded UTF8 text | MISSING_FIELD | `17` → BAD_TYPE; invalid UTF8 / over length → TEXT_LIMIT | — |

### SZ-36-P02: Sandbox.Preview

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "sessionId": "fixture:sandbox_preview_sessionid_existing",
  "patch": [
    {
      "op": "update",
      "target": "fixture:sandbox_preview_patch",
      "expectedHash": "fixture:old_hash",
      "value": "fixture:typed_value"
    }
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-36-P02-01 | `sessionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:sandbox_preview_sessionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-36-P02-02 | `patch: Typed[]` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |

### SZ-36-P03: Sandbox.Apply

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "previewHash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "expectedRev": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-36-P03-01 | `previewHash: Hash` | digest (hex proposal) | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |
| SZ-36-P03-02 | `expectedRev: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | Compare against consistent authoritative revision; older valid integer may still be STALE_REVISION. |

### SZ-36-P04: Sandbox.Undo

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "tokenId": "fixture:sandbox_undo_tokenid_existing",
  "expectedRev": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-36-P04-01 | `tokenId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:sandbox_undo_tokenid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-36-P04-02 | `expectedRev: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | Compare against consistent authoritative revision; older valid integer may still be STALE_REVISION. |

