# SZ-SPEC-38 — Моды, манифест и schema

**Milestone:** P5 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Vanilla/mods используют один registry. mod.toml: namespace,id,semver,game/schema,dependencies/conflicts,contentHash,author/license,localization. Data packs: страны, сценарии, policies, resources, recipes, tech, equipment, units, treaties, organizations, AI, events, UI, goals.

## 2. Модель и абстрактные формулы

lock=stable topoSort(dependencies,explicit overrides); contentHash=SHA256(canonical manifest+sorted paths+file hashes).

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

Критерий готовности: проверены тесты SZ-38-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Манифест, контентные схемы, resolver и lockfile

Proposed manifest fields: id, namespace, semver, supported gameVersionRange, schemaVersion, dependencies ranges, conflicts, explicit override priorities, author, license ID/URL, localization paths, contentHash. Hash generated from canonical normalized manifest excluding self hash, ordered normalized relative paths and file hashes. Don't accept placeholder hash/license for distributable pack. Manual user mods folder and manager MVP; Workshop later with own AppID and licensing. No untrusted native plugins.
| Directory/content kind | Required schema | Cross-reference validation |
|---|---|---|
| countries/history | ID, dates, source | regions, governments, events |
| resources | unit, scale, class | recipes and markets |
| factories/recipes | inputs/outputs, work | resource/tech/line IDs |
| technologies | prereq DAG | unlock refs |
| equipment/components | versions, slots/tags | recipe/tech variants |
| units | template and staff/stock | blueprint version |
| policies | typed effects, authority | law/ledger refs |
| clauses/treaties | typed parameters | party and obligations |
| organizations | charter rules | membership and funds |
| AI | weight/cadence profiles | authorized actions |
| events/scenarios | trigger, choice, dates | source/fiction and refs |
| localization/UI/art | localization keys, asset metadata | licenses and supported formats |
| goals | metric, threshold, duration | available game views |
Namespace collisions reject unless declared override with permission, operation add/replace/remove, exact target previous hash, reason and schema version. Origin chain retains base and modifier. No file-order last-write-wins. Example A base, B industry depends A, C scenario depends A/B → deterministic A,B,C. Add B→C dependency creates cycle; report chain. Version ranges resolve with consistent policy; lock chooses exact versions and hashes. If two overrides from B,C use same expected baseHash, conflict until explicit rule; cannot silently pick whichever scanned last.
Validator stages: scan permitted roots, reject traversal/symlink escaping root; manifest syntax and semver; dependency graph; licenses; parse data not execute; type/unit/range; foreign refs; chronology and geometry; DAG cycles; overrides; effective registry invariants; generate lock. Error report includes path, record ID, field, reason code and dependency chain. Lock includes engine/schema version, ordered pack IDs/versions/hashes, effective registry hash, modded feature flags. Save exact lock; MP compare before snapshot. No silently replacing missing pack with same name/different bytes. Hot removal active recipe or blueprint prohibited absent migration; migrations explicit mapping old IDs to new, preserve quantities and lineage.
Example data-only demo mod custom civilian resource unit item, new recipe with required base technology, localized names EN/UK/RU, scenario event offering factory investment, AI weight. All content uses same schema as built-in. Packaging validator rejects executable/native payload, unsafe paths, unsupported schema, missing license; optional script later under SDK whitelist. Server curator may offer exact lawful data pack, never automatically execute remote native code. UI mod manager lists versions/dependencies/conflicts/diffs, enable/disable until new campaign, compatibility screen for save/server, validator CLI error report. Tests shuffled file order hash equal, absent dependency, mismatch semver, cycle, duplicate namespace, wrong override hash, missing resource/tech, invalid unit, license unknown, invalid date, save exact lock, two clients differing only one content byte rejected.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-38-G01 | A baseline, B depends A, C depends B/A; files shuffled. | Resolve and Validate packs twice. | Order A,B,C stable, identical registry hash. |
| SZ-38-G02 | B depends C and C depends B. | Resolve. | Cycle path, no activated lock. |
| SZ-38-G03 | Two overrides same target expected base hash, no priority rule. | ApplyOverride resolver. | Conflict explicit, no file-order pick. |
| SZ-38-G04 | Client pack differs one byte from saved lock. | Activate/Net.Hello. | Save/join fail mismatch even matching semver. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-38-P01: Mod.Scan

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "roots": [
    "./mods"
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-38-P01-01 | `roots: Path[]` | approved relative path under designated root; normalize safely | MISSING_FIELD | `../private` → PATH_ESCAPE; symlink escaping root → PATH_ESCAPE | No arbitrary external file read/write or execution; permission and root policy enforced. |

### SZ-38-P02: Mod.Resolve

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "requested": [
    {
      "id": "fixture:base",
      "range": ">=0.1.0 <0.2.0"
    }
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-38-P02-01 | `requested: Range[]` | bounded package version constraints with IDs | MISSING_FIELD | `[{"id":"fixture:base","range":"not-semver"}]` → INVALID_VERSION_RANGE | Dependency solver reports chain on incompatible ranges. |

### SZ-38-P03: Mod.Validate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "packId": "fixture:mod_validate_packid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-38-P03-01 | `packId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:mod_validate_packid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-38-P04: Mod.ApplyOverride

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "overrideId": "fixture:mod_applyoverride_overrideid_existing",
  "targetHash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-38-P04-01 | `overrideId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:mod_applyoverride_overrideid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-38-P04-02 | `targetHash: Hash` | digest (hex proposal) | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |

### SZ-38-P05: Mod.Activate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "lockHash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-38-P05-01 | `lockHash: Hash` | digest (hex proposal) | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |

