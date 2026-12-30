# SZ-SPEC-47 — Релиз и универсальная передача

**Milestone:** P0/P8 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

P0→P8; human/AI re-inspect live repo and run tests; earliest incomplete runnable vertical slice. No docs-as-game. Source/license review, own AppID if shipping Steam, Windows/Linux release.

## 2. Модель и абстрактные формулы

ready=build∧tests∧playablePath∧saveRoundtrip∧ACL∧docs; no average of failed gates.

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

Критерий готовности: проверены тесты SZ-47-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Передача разработки, релизные гейты и roadmap traceability

| Milestone | First runnable vertical slice | Acceptance evidence |
|---|---|---|
| P0 | C++20 core clock/bus/save + pinned Godot date wizard | CMake/CTest actual build, Windows/Linux CI, roundtrip |
| P1 | temporal map and valid country/date, basic bot | source-labeled sample, 1955–2222 boundaries, replay |
| P2 | ledger → factory → stock → logistics | conservation and playable orders |
| P3 | decree and treaty editor + AI ratification | legal state transitions/test |
| P4 | original abstract design → prototype → production → unit | versioned inventory, safe abstractions |
| P5 | mod manifest/registry + cheats sandbox | deterministic lock and ACL/taint |
| P6 | headless server/direct IP/LAN + legitimate Steam test | two-client smoke, mismatch/role/reconnect |
| P7 | broader source-linked history/future + organizations | coverage and fictional provenance |
| P8 | long-run stability, large content/UX/server scale | measured benchmark, release checks |
Начало любой работы: git status, branch, exact live HEAD, last commits, file tree, actual code/tests and local changes. Do not trust historical SHA in HANDOFF as current main. Read AGENTS/HANDOFF/GDD/MASTER_GDD/ARCHITECTURE/DECISIONS/ROADMAP and relevant numbered specs; identify earliest incomplete milestone, select one narrow end-to-end task. Avoid endless docs or polishing before runnable core. If conflict with original GDD/accepted ADR, preserve requirement and record proposed ADR; no silent removal. No force push, delete user work, commit secrets, copy proprietary games, introduce real weapon procedures.
Work log fields date UTC, actor/model, branch/base SHA, scope and IDs, exact file diffs, build commands, test commands/status/output, actual verified behavior, unresolved issues, changed ADRs, commit/PR link, ONE next action. Distinguish planned, implemented, tested, released. Agent should read live repo and regenerate report after successful commit, not claim nonexistent game. No self-referential commit SHA requirement in same file; refer to current history and base SHA. If blocked by access/build dependency, record error and next safe step rather than invent output.
Release candidate: pin engine/toolchain/deps, reproducible builds and hashes, platform artifacts Windows/Linux, actual run/install smoke, settings/save compatibility/migrations, content licenses/provenance, mod schema and lock support, sanitized error reporting, security/ACL, rollback/download integrity. Steam own AppID and legitimate distribution review; AppID480 dev-only, not shipping. Dedicated service docs deployment and persistence tested, no private secrets. Screenshots must show actual functionality, not fake static UI. Changelog distinguishes features, known gaps, migrations, breaking changes and test evidence. External services optional for offline.
Decision log ADR fields ID,title,status proposed/accepted/superseded, context, constraints, considered alternatives, decision, consequences, migration plan, tests/acceptance, owner/date. Open ADRs from original DECISIONS (GDExtension boundary, SQLite/history storage, wire protocol, save migration scheme, Lua sandbox, map/imagery licenses) remain open until warranted tests. New proposal names in specs not code commitments, may be mapped to implementation with explicit trace. Acceptance gates cannot be averaged; failed mandatory test blocks completion. P0 immediate next: deterministic WorldState/SimClock/CommandBus C++20 CMake/CTest, versioned snapshot roundtrip, minimal Godot wizard with date validation and sample country, Linux/Windows CI and real launch instructions. Only mark P0 complete after code and reproducible run.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-47-G01 | Live repo only documents, handoff old SHA. | Inspect tree/HEAD and try actual build discovery. | Code/tests absent explicitly, P0 remains incomplete. |
| SZ-47-G02 | P2 prototype planned while P0 not runnable. | SelectSlice. | Choose P0 small runnable slice or explicit ADR exception. |
| SZ-47-G03 | Feature code compiles but no GUI and roundtrip test. | AttachEvidence. | Partial implementation, not verified DONE. |
| SZ-47-G04 | Release candidate has test AppID480 and no own AppID. | Release.Prepare. | Gate denied; report dev-only status, verified artifact required. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-47-P01: Dev.Inspect

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "repo": "https://github.com/pon4ikisdonut/strategiczero",
  "branch": "main"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-47-P01-01 | `repo: URL` | explicit repository URL, not arbitrary command | MISSING_FIELD | `not-a-url` → BAD_URL | Development inspection targets known repo only; no credential exposure. |
| SZ-47-P01-02 | `branch: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:dev_inspect_branch_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-47-P02: Dev.SelectSlice

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "milestoneId": "fixture:dev_selectslice_milestoneid_existing",
  "scope": "fixture:dev_selectslice_scope_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-47-P02-01 | `milestoneId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:dev_selectslice_milestoneid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-47-P02-02 | `scope: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:dev_selectslice_scope_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-47-P03: Dev.RecordADR

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "decisionId": "fixture:dev_recordadr_decisionid_existing",
  "choice": "fixture_choice"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-47-P03-01 | `decisionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:dev_recordadr_decisionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-47-P03-02 | `choice: Text` | bounded UTF8 text | MISSING_FIELD | `17` → BAD_TYPE; invalid UTF8 / over length → TEXT_LIMIT | — |

### SZ-47-P04: Release.Prepare

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "commit": "0123456789abcdef0123456789abcdef01234567",
  "platforms": [
    "windows-x64",
    "linux-x64"
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-47-P04-01 | `commit: SHA` | full Git SHA in verified repo context | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |
| SZ-47-P04-02 | `platforms: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["windows-x64","windows-x64"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |

### SZ-47-P05: Dev.UpdateHandoff

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "sessionId": "fixture:dev_updatehandoff_sessionid_existing",
  "nextAction": "Build P0 smoke test"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-47-P05-01 | `sessionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:dev_updatehandoff_sessionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-47-P05-02 | `nextAction: Text` | bounded UTF8 text | MISSING_FIELD | `17` → BAD_TYPE; invalid UTF8 / over length → TEXT_LIMIT | — |

