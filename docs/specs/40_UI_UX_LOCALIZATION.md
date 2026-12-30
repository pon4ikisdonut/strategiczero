# SZ-SPEC-40 — UI и локализация

**Milestone:** P0/P8 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Оригинальный темный map-first центр: дата/пауза/бюджет/tension, ministries, map, inspector, event feed. Dockable/multi-monitor; поиск, фильтры, контраст, colorblind, remap, EN/UK/RU; ключевые действия через GUI.

## 2. Модель и абстрактные формулы

ViewModel=project(authorizedView,locale,filters); UI state separate from world hash.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Workspace{id,docks,viewport,theme,scale}`
- `Window{id,domain,actions,capabilities}`
- `Loc{key,locale,text,placeholders}`
- `Binding{action,chord,context}`

## 4. Состояния и инварианты

Intent idle→pending→ack/rejected; panels opened/docked/hidden; view ready/stale/refreshing.

Accessibility and localization can change rendering but not calculations, permissions or deterministic state.

## 5. Команды, проверки и UX

### SZ-40-C01 — `UI.OpenWindow`

- Payload: `windowId:Id; ref:Id?`.
- Предусловия и переход: Check visible domain, immutable view.
- Граничное условие: Недоступная вкладка не получает secret.
- UI / проверяемый сценарий: Меню.

### SZ-40-C02 — `UI.SubmitIntent`

- Payload: `actionId:Id; payload:Typed; revision:u64`.
- Предусловия и переход: Pending until server ACK.
- Граничное условие: Denied не отображается done.
- UI / проверяемый сценарий: Ошибки и retry.

### SZ-40-C03 — `UI.SaveLayout`

- Payload: `layout:Typed`.
- Предусловия и переход: Локальные docks/scale; clamp visible positions.
- Граничное условие: Отсоединение монитора не теряет окна.
- UI / проверяемый сценарий: Reset layout.

### SZ-40-C04 — `UI.SetLocale`

- Payload: `locale:Enum`.
- Предусловия и переход: Valid pack, placeholder check, fallback EN.
- Граничное условие: Не меняет UTC/IDs/hash.
- UI / проверяемый сценарий: Языковые настройки.

## 6. Межсистемные связи

- [05 GIS и карта Земли](05_EARTH_MAP_GIS.md)
- [11 Законы, указы и программы](11_LAWS_DECREES.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [24 Конструктор техники](24_EQUIPMENT_DESIGNER.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-40-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Командный интерфейс, окна, ошибки и доступность

Original dark professional map-first layout: topbar date/time controls, treasury and global political tension; left ministry navigation; center globe/flat map; right entity inspector; bottom event feed, optional dockable windows and multi-monitor. User-facing information meaningful, high density with scalable fonts, no decorative clutter. Key actions via GUI; console optional. Local layouts not serialized into authoritative game state, stored user profile.
| Window | Primary visible object | Main interaction |
|---|---|---|
| New Campaign | date, coverage, countries | start wizard |
| Government/Cabinet | offices, mandates | proposals/delegation |
| Laws/Parliament | drafts, seats, votes | editor/approval |
| Economy/Treasury | budget/ledger/debt | appropriation/filters |
| Trade/Markets | resource orders, FX | contract/buy/sell |
| Infrastructure/Construction | sites/projects | plan and commission |
| Production/Warehouse | queue/lots/reservations | enqueue/transfer |
| Equipment Designer | slots, versions, cost | create/freeze |
| Research | tech DAG and labs | prioritization |
| Units/OOB | abstract readiness and inventory | assemble/support orders |
| Diplomacy/Treaties | relations/revisions/clauses | negotiate/ratify |
| Organizations | charter/members/fund | votes/admission |
| Crisis/Recovery | political tension/aid | consult/rebuild |
| Historical Encyclopedia | dated source facts | search/view |
| Observer | authorized world view | follow/filter |
| Sandbox/Console | preview and typed registry | audit edits |
| Mods | manifest/lock/diffs | validate/activate |
| Server/Lobby/Admin | players, roles, versions | join/manage |
| Save/Replay/Settings | version and compatibility | save/load/settings |
Viewmodel carries authorized entity IDs, revision, unit/period, confidence, locale keys, action descriptors and denial reasons. UI never mutates authoritative stock optimistically; pending state until Ack, refresh revision after rejection, no automatic retry with new transaction semantics. For query no command capability needed except visibility. Search and sorting scoped to allowed data. Background task long generation shows progress, cancel before commit; modal previews financial/physical/legal effects. Unknown uses explicit marker and tooltip, not zero. Stale view warning and refresh state distinct from empty result. All texts localizable EN/UK/RU, keys namespaced, placeholder type and plurality validated, fallback EN with diagnostic, no translating stable IDs. Dates localized display but UTC simulation retained.
Accessibility: remappable controls including console, keyboard navigation, focus order, contrast and colorblind patterns in maps, font scaling at 100/125/150%, resizable table columns, no color-only state labels, reduced motion option, clear errors/status and confirmation for destructive edits. Dock windows across monitors; if monitor disconnected clamp to visible bounds, restore layout/reset. UI target 1080p and smaller/resizable with responsive panels, measured not promised. Test keyboard navigation new campaign→factory order→save, colorblind layer distinguishes sovereignty/control/claim, 150% font no clipped essential controls, locale changes don't alter hashes, missing localized key fallback, denied command status, reconnect refresh, no secret field in viewmodel/search/cache, UI screenshot/actual run evidence.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-40-G01 | User with no treasury capability opens finance window via shortcut. | Open and submit expense. | Allowed read only if visible, intent denied; no secret fields. |
| SZ-40-G02 | Pending production command later rejected shortage. | UI submit and receive result. | Pending→rejected with reason, no optimistic stock output. |
| SZ-40-G03 | Switch EN→UK→RU while selected entity ID and tick fixed. | Refresh view, save layout. | Strings change; IDs, UTC and world hash unchanged. |
| SZ-40-G04 | 150% font, colorblind option, disconnect secondary monitor. | Open essential wizard and docked inspector. | Controls reachable, patterns distinguish layers, window returns onscreen. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-40-P01: UI.OpenWindow

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "windowId": "fixture:ui_openwindow_windowid_existing",
  "ref": "fixture:ui_openwindow_ref_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-40-P01-01 | `windowId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:ui_openwindow_windowid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-40-P01-02 | `ref: Id?` | ID ref (common contract) | optional absent/null | `fixture:ui_openwindow_ref_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-40-P02: UI.SubmitIntent

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "actionId": "fixture:ui_submitintent_actionid_existing",
  "payload": {
    "lineId": "fixture:line",
    "recipeRef": "fixture:recipe",
    "qty": "4"
  },
  "revision": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-40-P02-01 | `actionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:ui_submitintent_actionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-40-P02-02 | `payload: Typed` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |
| SZ-40-P02-03 | `revision: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | Compare against consistent authoritative revision; older valid integer may still be STALE_REVISION. |

### SZ-40-P03: UI.SaveLayout

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "layout": {
    "panels": [
      {
        "windowId": "fixture:economy",
        "dock": "left"
      }
    ],
    "scale": "1.25"
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-40-P03-01 | `layout: Typed` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |

### SZ-40-P04: UI.SetLocale

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "locale": "en"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-40-P04-01 | `locale: Enum` | closed registry enum, case-sensitive; declared allowed values en, uk, ru | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |

