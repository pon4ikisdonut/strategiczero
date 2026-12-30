# SZ-SPEC-07 — Сценарии и будущее

**Milestone:** P1/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Bookmarks 1955,1962,1983,1991,1994,2000,2010,2020 и проверенная современность; любые промежуточные даты через replay. 2027–2222 явно fictional, исторические события после старта не принудительны.

## 2. Модель и абстрактные формулы

futureSeed=Hash(worldSeed,baseHash,year,domain); annual transition uses bounded models and same ledgers.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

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

Критерий готовности: все SZ-07-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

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
