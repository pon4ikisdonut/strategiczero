# SZ-SPEC-07 — Сценарии и будущее

**Milestone:** P1/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Bookmarks 1955,1962,1983,1991,1994,2000,2010,2020 и проверенная современность; любые промежуточные даты через replay. 2027–2222 явно fictional, исторические события после старта не принудительны.

## 2. Модель и абстрактные формулы

futureSeed=Hash(worldSeed,baseHash,year,domain); annual transition uses bounded models and same ledgers.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Scenario{id,bookmark,overrides,goals,refs}`
- `Projection{seed,horizon,modelVersion,fiction}`
- `Preview{date,coverage,summary,hash}`

## 4. Состояния и инварианты

Scenario: selected→previewed→generating→validated→ready/failed; projection: fictional at all future dates.

A procedural future may inherit known base facts but projected values have separate origin, seed and model version.

## 5. Команды, проверки и UX

### SZ-07-C01 — `Scenario.Preview`

- Payload: `date:Date; seed:u64`.
- Предусловия и переход: Показать базу, пробелы, fiction и ожидаемую сложность генерации.
- Граничное условие: Нельзя обещать точность далекого будущего.
- UI / проверяемый сценарий: Мастер; 2222 не выдает современный snapshot как достоверный.

### SZ-07-C02 — `Scenario.Materialize`

- Payload: `previewHash:Hash; patches:Typed[]`.
- Предусловия и переход: Применить события до старта, затем явные counterfactual overrides.
- Граничное условие: Смена пакета делает preview stale.
- UI / проверяемый сценарий: Сравнение исторического и альтернативного мира.

### SZ-07-C03 — `Scenario.GenerateFuture`

- Payload: `baseId:Id; date:Date; seed:u64`.
- Предусловия и переход: Генерировать bounded ежегодные шаги; сохранять provenance fictional.
- Граничное условие: Отмена до публикации не меняет кампанию.
- UI / проверяемый сценарий: Progress; один seed и version дают один hash.

## 6. Межсистемные связи

- [02 Режимы и мастер кампании](02_CAMPAIGN_MODES.md)
- [03 Календарь, время и scheduler](03_CALENDAR_SIMULATION_CLOCK.md)
- [04 Исторические данные и происхождение](04_HISTORICAL_DATA_PROVENANCE.md)
- [06 Государства и преемственность](06_COUNTRIES_BORDERS_SUCCESSION.md)
- [34 Боты и планирование](34_AI_BOTS.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-07-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Генерация будущего, сценарные патчи и воспроизводимость

Стадии: выбрать последний достаточно покрытый base snapshot; создать отдельный branch/projection ID; определить policy для unknown полей; запустить bounded annual updates экономики, демографии, институтов, технологий и событий; проверить связи и ledgers; сохранить fixture hash; показать preview. Начиная с 2027 будущие значения всегда fictional. Исторические наблюдения в базовом состоянии остаются с исходным provenance, но изменения после горизонта не становятся историческими фактами. Дата на 2222-12-31 допустима, не означает наличие реально известной политической карты. Сценарий может создать вымышленные страны только через canonical succession.
Projection manifest: observedBaseDate, baseSnapshotHash, targetDate, worldSeed, generator version, content lock, per-domain RNG stream IDs, rules hash, generated event references, missing-data policy, finalStateHash, coverage report. RNG domains независимы: косметическое событие не меняет рынок. Пересчет новой версии создает новый projection cache key; старое сохранение продолжает использовать исходный immutable snapshot. Если процесс отменен, staging удаляется без частично созданной кампании. Темп генерации измеряется до обещаний.
Генератор использует те же model constraints, что обычная игра. Наука требует lab/людей/денег, индустрия объемов поставок, государственное изменение законного или сценарного события, демографические когорты не отрицательны. Год не открывает автоматически все технологии. Долг ограничен покупателями и политикой, инвестиция требует ресурса. Не вводить бесконечные показатели из рекурсивного роста; configurable caps и проверка finite sums. Будущее допускает новые институты, рынки, союзы и технологические классы, но все явно fiction.
Контрфактический патч: operation add/update/delete typed record, expected hash, rationale, source status, effective date; применение через staging, валидация географии, страна существует к дате, договор не раньше сторон, ресурс/единица зарегистрирован. Не редактировать исторический source pack. Начальные goals и события сценария могут создавать правдоподобные альтернативы, но история после старта не принудительна.
| Case | Проверка |
|---|---|
| 1955-01-01 | historical base with coverage |
| synthetic boundary−1 and boundary | chronological replay |
| 1994 curated diplomatic context | historical facts separate alternate choices |
| date before latest observation gap | explicit estimates/unknown |
| 2027-01-01 | fictional label everywhere |
| 2104-02-29 | leap day accepted |
| 2222-12-31 | final valid future start |
| different mod hash | generation cache miss |
| same seed and generator | exact final hash |

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-07-G01 | Bookmark 1990, событие Jan1 1991, старт Dec31 1990. | Materialize до события; после старта пройти год без forced historical event. | Снимок до события; история может ветвиться, событие не обязано случиться. |
| SZ-07-G02 | BaseHash H, seed7, target 2222, model M. | Generate twice, затем seed8. | Первый и второй hash одинаковы, третий может отличаться; все projections fictional. |
| SZ-07-G03 | Preview target 2027 с lock L1, затем mod lock L2. | Materialize старый previewHash. | Stale reject, новый preview сообщает fiction и новый lock. |
| SZ-07-G04 | Future generator встречает недоступную технологию prereq. | Создать следующий annual step. | Не unlock автоматически; либо выполняются canonical requirements, либо tech locked. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-07-P01: Scenario.Preview

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "date": "2000-02-29",
  "seed": 7
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-07-P01-01 | `date: Date` | ISO YYYY-MM-DD; valid Gregorian date; campaign range when relevant | MISSING_FIELD | `2100-02-29` → INVALID_DATE; `2222-13-01` → INVALID_DATE | — |
| SZ-07-P01-02 | `seed: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | — |

### SZ-07-P02: Scenario.Materialize

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "previewHash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "patches": [
    {
      "op": "update",
      "target": "fixture:scenario_materialize_patches",
      "expectedHash": "fixture:old_hash",
      "value": "fixture:typed_value"
    }
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-07-P02-01 | `previewHash: Hash` | digest (hex proposal) | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |
| SZ-07-P02-02 | `patches: Typed[]` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |

### SZ-07-P03: Scenario.GenerateFuture

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "baseId": "fixture:scenario_generatefuture_baseid_existing",
  "date": "2000-02-29",
  "seed": 7
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-07-P03-01 | `baseId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:scenario_generatefuture_baseid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-07-P03-02 | `date: Date` | ISO YYYY-MM-DD; valid Gregorian date; campaign range when relevant | MISSING_FIELD | `2100-02-29` → INVALID_DATE; `2222-13-01` → INVALID_DATE | — |
| SZ-07-P03-03 | `seed: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | — |

