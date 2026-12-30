# SZ-SPEC-06 — Государства и преемственность

**Milestone:** P1/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Стабильный ID страны не ISO; правовой суверенитет, фактический контроль, притязание и признание независимо. Разделение/объединение распределяет активы и обязательства.

## 2. Модель и абстрактные формулы

A_i=floor(A×populationShare_i), остаток по stable ID; физические активы передаются по месту, не долям.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Country{id,names,aliases,capital,regime,existence}`
- `Territory{region,sovereign,controller,claims,interval}`
- `SuccessionPlan{oldIds,newIds,assets,treaties}`
- `Recognition{from,to,status,date}`

## 4. Состояния и инварианты

Country: proposed→recognized/existing→dissolved/successor; title/control/claim all independent.

On split, legal entity status and property settlement must complete together or roll back; history retains former IDs.

## 5. Команды, проверки и UX

### SZ-06-C01 — `Country.ApplySuccession`

- Payload: `planId:Id; revision:u32`.
- Предусловия и переход: Все новые ID и доли валидны; атомарно распределить население, долг, запасы, договоры.
- Граничное условие: Неделимый актив одному или escrow, спорные обязательства отмечены.
- UI / проверяемый сценарий: Мастер сопоставления; суммарные активы сохраняются.

### SZ-06-C02 — `Region.TransferControl`

- Payload: `regionId:Id; controllerId:Id; cause:Id`.
- Предусловия и переход: Изменить de facto контроль; пересмотреть доступ грузов.
- Граничное условие: Не менять суверенитет автоматически.
- UI / проверяемый сценарий: Двойные слои карты; claim остается.

### SZ-06-C03 — `Region.TransferTitle`

- Payload: `regionId:Id; countryId:Id; treatyId:Id`.
- Предусловия и переход: Только действующий инструмент; изменить юридический статус.
- Граничное условие: Де-факто контроль может отличаться.
- UI / проверяемый сценарий: Таймлайн территории; население не телепортируется.

### SZ-06-C04 — `Country.Recognize`

- Payload: `targetId:Id; status:Enum`.
- Предусловия и переход: Право внешней политики, направленное отношение.
- Граничное условие: A→B не значит B→A.
- UI / проверяемый сценарий: Матрица признания.

## 6. Межсистемные связи

- [04 Исторические данные и происхождение](04_HISTORICAL_DATA_PROVENANCE.md)
- [05 GIS и карта Земли](05_EARTH_MAP_GIS.md)
- [08 Население и общество](08_POPULATION_SOCIETY.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-06-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
