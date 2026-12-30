# SZ-SPEC-11 — Законы, указы и программы

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Draft→jurisdiction→cost→approval→budget→implementation→monitor→repeal/amend. Налоги, промышленность, приватизация, образование, энергия, медицина, соцподдержка, экология, торговля; не магические buffs.

## 2. Модель и абстрактные формулы

effect=target×completedFraction×quality; spent≤funded; effects time bounded.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `PolicyDef{id,authority,cost,effects,conflicts}`
- `Draft{id,revision,parameters,status}`
- `Program{id,law,phases,reservation,progress}`
- `Impact{id,metric,delta,expires}`

## 4. Состояния и инварианты

Draft→legalReview→approved/rejected→funded→implementing→active→amended/repealed; program may be blocked.

Approval and funding are distinct; changing budget after approval pauses only unfunded phases.

## 5. Команды, проверки и UX

### SZ-11-C01 — `Law.Draft`

- Payload: `templateId:Id; params:Map`.
- Предусловия и переход: Проверка schema и смета, ничего не применять.
- Граничное условие: Цена stale после изменения рынка.
- UI / проверяемый сценарий: Редактор; draft не меняет налог.

### SZ-11-C02 — `Law.Approve`

- Payload: `draftId:Id; voteId:Id?`.
- Предусловия и переход: Юрисдикция, hash голосования, обязательные согласия.
- Граничное условие: Изменение текста после голосования требует нового.
- UI / проверяемый сценарий: Redline; неверный hash отклонен.

### SZ-11-C03 — `Law.Fund`

- Payload: `programId:Id; amount:Money`.
- Предусловия и переход: Казначейский резерв; частичная смета допустима по фазам.
- Граничное условие: Два проекта не резервируют те же деньги.
- UI / проверяемый сценарий: Смета; reserve≤available.

### SZ-11-C04 — `Law.TickPhase`

- Payload: `programId:Id; phaseId:Id`.
- Предусловия и переход: Списание ресурсов/часов, частичный измеримый эффект.
- Граничное условие: Shortage замораживает, без бесплатного эффекта.
- UI / проверяемый сценарий: Progress; 50% работы не 100% результата.

### SZ-11-C05 — `Law.Repeal`

- Payload: `lawId:Id; instrument:Id`.
- Предусловия и переход: Прекратить будущие эффекты, вернуть неиспользованный резерв.
- Граничное условие: Потраченные средства и обязательства остаются.
- UI / проверяемый сценарий: Последствия; повтор не возвращает деньги.

## 6. Межсистемные связи

- [09 Конституция и правительство](09_GOVERNMENT_CONSTITUTION.md)
- [10 Парламент и выборы](10_PARLIAMENT_ELECTIONS.md)
- [12 Кабинет и AI-министры](12_CABINET_DELEGATION.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-11-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Библиотека законов, программ и юридическая проверка

| Template | Параметры | Издержки | Эффект и ограничения |
|---|---|---|---|
| Income tax | brackets/rate, effective date | администрирование | marginal tax, без ретроспективного эффекта |
| Industry grant | eligible sector, cap, duration | средства | грант не равно commissioned capacity |
| Nationalization | assets, compensation, date | liability | меняется owner, не location |
| Privatization | assets, valuation, buyer | платеж покупателя | нет выдуманного покупателя |
| Education | places, skill, years | здания/труд/бюджет | выпуск после завершения |
| Energy | region, infrastructure class | capacity projects | без ввода и топлива нет выпуска |
| Healthcare | cohort, service level | operating costs | capacity/demand ограничены |
| Social support | eligible group, payment schedule | appropriation | actual payment vs obligation |
| Environmental | industry classes, standard tag, deadline | compliance investment | transition period |
| Trade controls | goods, partners, exceptions | administration | active restrictions |
| Emergency | scope, expiry, review body | emergency reserve | полномочия истекают |
| R&D grant | lab/field, hours, cap | staff, budget | generic research progress |
Шаблон содержит authority action, required approvals, budget cost formula, effect targets, conflict tags, schedule, SunsetRule, RepealRule, visibility, source. Игрок может ввести название и декларативный текст, однако текст не становится исполняемым кодом, только typed clauses. Юридический валидатор проверяет rule version текущей constitution, региональную юрисдикцию, влияние на существующие инструменты, сроки, обязательные органы, совместимость с международными обязательствами. Конфликт сообщает ссылки на акты, не удаляет их silently. Стоимость и forecast имеют computedAt/revision, при изменении цены пересчитать до approve.
Финансовая проверка отдельно от юридической. Approved bill может быть unfunded; нельзя имитировать полное исполнение, пока нет средств. Программа разделена на tranches, каждая с requirements, start/due, milestones, effects, reserve IDs и status. Если первый этап выполнен на 50%, эффект ограничен его mapping; нельзя сразу применять полный national modifier. После завершения phase фиксируется irreversible expense, monitoring сравнивает target и actual с причиной. Repeal прекращает будущие фазы и освобождает только оставшиеся ресурсы, сохранит архив обязательств.
Пример: закон об изменении налога с effective 1 апреля утвержден 15 марта. До 1 апреля используются прежние правила. Финансовое ведомство видит прогноз, но March receipts не переписываются. Если новая ставка меняется после голосования, revision/hash другой, требуется approval. Образовательная программа 100 мест получает фонд только на 40 и staffing 30; active seats ≤30, реальные выпускники после периода. Политическое недовольство от невыполненных обещаний рассчитывается отдельным событием, не выдает деньги.
Команды дополнения: Law.CloneRevision(draftId,patch,expectedHash) создает новый draft; Law.Suspend(programId,instrumentId,untilTick) останавливает будущую работу; Law.Report(programId,period) формирует публичный/закрытый отчет; Law.Amend(lawId,newRevision,instrumentId) создает legal version, не заменяет архив. Форма UI отображает draft status, требуемые голоса, смету по периодам, конфликтующие clauses, список affected entities и прогноз ограничений. Tests: contradictory jurisdiction; incomplete ratification; stolen minister capability; duplicate reserve; cancel funded tranche; policy effective tick; expired emergency; rollback late validation; save midway implementation.
