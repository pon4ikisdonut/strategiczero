# SZ-SPEC-33 — Организации и союзы

**Milestone:** P3/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Устав, штаб-квартира, членство, admission/expulsion, голоса/veto, взносы, институты, исследование, общий рынок/валюта, арбитраж.

## 2. Модель и абстрактные формулы

weightedYes=Σ eligible yes weights; quorum and veto separately; fund=dues+grants−spent.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Organization{id,name,charter,hq,status}`
- `Membership{id,org,country,role,status,dues}`
- `Motion{id,agenda,rule,ballot,status}`
- `Fund{id,currency,account}`

## 4. Состояния и инварианты

Organization proposed→chartered→active→dissolved; membership application→admitted→active→suspended/withdrawn/expelled.

Dues owed before exit remain unless charter cancels them; votes record membership eligibility at ballot time.

## 5. Команды, проверки и UX

### SZ-33-C01 — `Org.Create`

- Payload: `charterHash:Hash; founders:Set`.
- Предусловия и переход: Согласованный устав, создать org и отдельный счет.
- Граничное условие: Не объединять казны стран.
- UI / проверяемый сценарий: Мастер устава.

### SZ-33-C02 — `Org.Apply`

- Payload: `orgId:Id; countryId:Id`.
- Предусловия и переход: Admission rules, pending.
- Граничное условие: Дубликат active application запрет.
- UI / проверяемый сценарий: Заявки.

### SZ-33-C03 — `Org.Vote`

- Payload: `motionId:Id; memberId:Id; choice:Enum`.
- Предусловия и переход: Активный eligible member; вес зафиксирован.
- Граничное условие: Veto только уполномоченных.
- UI / проверяемый сценарий: Таблица.

### SZ-33-C04 — `Org.AssessDues`

- Payload: `orgId:Id; period:Period`.
- Предусловия и переход: Создать invoices один раз.
- Граничное условие: Просрочка не удаляет страну.
- UI / проверяемый сценарий: Бюджет.

### SZ-33-C05 — `Org.EndMembership`

- Payload: `memberId:Id; instrumentId:Id`.
- Предусловия и переход: Уставная процедура, завершить права с даты.
- Граничное условие: Старые votes и obligations остаются.
- UI / проверяемый сценарий: История.

## 6. Межсистемные связи

- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [17 Торговля, валюта и санкции](17_TRADE_FX_SANCTIONS.md)
- [30 Дипломатия и отношения](30_DIPLOMACY_RELATIONS.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)
- [32 Переговоры, ратификация и соблюдение](32_NEGOTIATION_RATIFICATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-33-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Организации, уставы, общие рынки и институты

Organization charter typed structure: founding parties, legal status, headquarters and access, admission/withdrawal/expulsion, member types (full, associate, observer), vote weights and eligibility, quorum/threshold/veto per motion type, rotating leadership/offices, dues formula and currency, common funds, shared policy scope, dispute rules and sunset. Membership has country and effective interval, status, rights, outstanding dues and signed charter version. Charter amendment new approved version; prior votes remain immutable. Country may belong to multiple organizations but compatibility constraints explicit; no magical common legal regime.
| Motion class | Inputs | Outcome |
|---|---|---|
| admission | applicant, requirements, consent | new membership |
| suspension/expulsion | member, instrument, procedure | limited rights/exit |
| budget | contribution schedule, appropriation | organization fund |
| common project | scope, funds, participant shares | research/aid/market infrastructure |
| dispute | parties, authority, evidence | mediation/award |
| charter amendment | new revision, threshold | versioned charter |
| policy coordination | member scope, legal authority | defined future measures |
| political assurance/security consultation | abstract clause tags | game political commitments |
Weighted voting uses eligibility snapshot at ballot opening or declared charter policy. Example three members weights3,2,1, total6, 2/3 threshold=4; yes3+1=4 passes threshold if quorum met and no authorized veto. Veto separate right and type, not universal for every member. Abstain/absent separate. Admission request cannot create voting rights until effective membership. Exit date changes future eligibility, not historic records. Dues owed before exit remain unless explicit clause. Observers receive public/authorized views, not votes.
Fund is separate account/currency, inflow from accepted dues/grants; expenditure requires motion and reserve. National appropriations cannot be spent simply by organization without valid contribution. Common currency/market optional institution: define currency ID, FX/clearing, eligible trade scope, common tariff rule, membership eligibility, transition plan; can't merge cash balances on membership automatically. Joint research allocates labs/work/cost shares and rights through canonical research system. Collective defense obligation is explicit fictional legal tag, no real military operations. Shared treaty and organization membership independent: exiting one doesn't silently invalidate all bilateral agreements.
Headquarters relocation through valid resolution and host consent; no ownership transfer by default. Dissolution settlement allocates assets, unpaid debts, archive, pending motions; not disappear balances. Bots propose and join organizations using same treaty/utility models and bounded information. UI institution directory, charter designer, membership applications, vote panel with threshold/veto, dues invoice/payment, shared projects, legal/fund inspector, exit preview. Tests failed quorum despite majority, unauthorized veto, repeated dues invoice, defaulted dues, member exit mid-vote according rule, shared project insufficient funds, common currency not duplicated, dissolution settlement, secret motion permissions.
