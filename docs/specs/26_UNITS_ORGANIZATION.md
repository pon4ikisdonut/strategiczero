# SZ-SPEC-26 — Формирования и снабжение

**Milestone:** P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Министерство→род→формирование→unit. Персонал, training, morale, condition, assigned equipment и supply; абстрактные индексы.

## 2. Модель и абстрактные формулы

readiness=min(staffFill,equipFill,supply)×training×condition, 0..1.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Formation{id,parent,branch,owner}`
- `Unit{id,formation,region,personnel,assignments,readiness,order}`
- `Template{id,roles,requiredStock,staff}`
- `Assignment{id,unit,lot,qty}`

## 4. Состояния и инварианты

Unit forming→active→training/servicing→reserve/disbanded; assignment held→released/damaged.

Personnel training and materiel are separate constraints; disbanded unit archived, ID not reused.

## 5. Команды, проверки и UX

### SZ-26-C01 — `Unit.DefineTemplate`

- Payload: `templateId:Id; roles:Map; staff:u32`.
- Предусловия и переход: Валидные generic классы, version.
- Граничное условие: Изменение не затрагивает прежние units.
- UI / проверяемый сценарий: Редактор структуры.

### SZ-26-C02 — `Unit.Assemble`

- Payload: `templateRef:Id; region:Id; count:u32`.
- Предусловия и переход: Люди и лоты доступны; assignments atomic.
- Граничное условие: Один лот не назначен двум units.
- UI / проверяемый сценарий: Мастер комплектации.

### SZ-26-C03 — `Unit.Reassign`

- Payload: `unitId:Id; parentId:Id`.
- Предусловия и переход: Право и дерево без cycles.
- Граничное условие: Нельзя родитель-потомок.
- UI / проверяемый сценарий: OOB.

### SZ-26-C04 — `Unit.Train`

- Payload: `unitId:Id; hours:Qty`.
- Предусловия и переход: Часы, расходники, supply; bounded training.
- Граничное условие: Нет supply→pause.
- UI / проверяемый сценарий: Readiness.

### SZ-26-C05 — `Unit.Dissolve`

- Payload: `unitId:Id; disposition:Id`.
- Предусловия и переход: Вернуть доступные люди/запасы, учесть damaged.
- Граничное условие: Повтор не возвращает еще.
- UI / проверяемый сценарий: Подтверждение.

## 6. Межсистемные связи

- [15 Труд, образование и кадры](15_LABOR_EDUCATION.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [22 Транспорт и логистика](22_LOGISTICS_TRANSPORT.md)
- [24 Конструктор техники](24_EQUIPMENT_DESIGNER.md)
- [27 Абстрактное игровое командование](27_ABSTRACT_MILITARY_COMMAND.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-26-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Военная организационная структура — игровые абстракции

Data objects: DefenseInstitution (legal mandate/owner), Branch (category), Formation (parent, role, region), UnitTemplate (version, abstract role slots, personnel requirements, equipment classes, generic upkeep), Unit (templateRef, parent, region, personnel, assignments, training, morale, supply, condition, status), Assignment (lotRef, qty, quality, locator), ServiceOrder. Hierarchy group tree cannot cycle; child owner/branch compatibility checked; disband archives persistent ID. Geography at region level; no real operational layouts or targeting.
Assembly path: select template → determine personnel and equipment requirements → choose storage and region → validate legal/command authority → reserve both personnel and lots → create forming unit → consume/assign at readiness checkpoint → active. Build equipment through production, not spawn default. If template requires100 staff and10 items but only80+10 available, either incomplete formation explicitly allowed with fill .8 or full assembly rejects; no magic 20 staff. Template edits create version, not replace all active structures. Training uses allocated hours and generic supply; no real combat training instructions. Maintenance uses spare parts and work; damaged assignment lowers equipmentFill.
| Metric | Range/meaning | Inputs |
|---|---|---|
| staffFill | 0..1 | assigned / required |
| equipmentFill | 0..1 | usable assigned / required |
| supplyIndex | 0..1 | delivered game supply vs demand |
| training | 0..1 | accumulated generic exercise work |
| morale | 0..1 | abstract conditions/policy |
| condition | 0..1 | service record |
| readiness | bounded aggregate | min fill×training×condition |
Example staff .8, equip .9, supply .7, training .75, condition .9 → min=.7, readiness .4725 before rounding. This is a game score, not actual readiness assessment. Do not add real unit locations/weapon details without source and safe abstraction. Logistics requirement per period based on template generic supply categories (civilian goods, spare parts, fuel game unit), route graph warehouse capacity. Assignments held physically in unit locator, not freely marketable. Reassign parent checks same owner, no cycle, role authority; moving unit generic region progress uses abstract order, no real path optimization.
Dissolve disposition releases staff to eligible cohort and equipment to valid storage, damaged/retired separately; active order canceled according to policy, WIP service tracked. Count before/after personnel and items conservation. Unit removal cheat still logs explicit disposal. UI OOB tree filters branch/formation, readiness breakdown, required/assigned stock, service queue, legal order availability, supply bottleneck. Tests missing personnel, double assign, wrong owner, hierarchy cycle, partial assembly, training no supply, maintenance bound, disband repeated, storage full on return, save while forming.
