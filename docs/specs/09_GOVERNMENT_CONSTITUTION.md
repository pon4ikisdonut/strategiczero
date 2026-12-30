# SZ-SPEC-09 — Конституция и правительство

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Режим, лидер, ведомства, парламент, суд, автономия, гражданские свободы, коррупция и легитимность. Законность отделена от популярности.

## 2. Модель и абстрактные формулы

L'=clamp(L+effects−unmetCommitments,0,100); jurisdiction via authorityMatrix.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Constitution{id,version,regime,authority,amendment}`
- `Office{id,country,holder,term,permissions}`
- `Institution{id,type,scope,status}`

## 4. Состояния и инварианты

Office: vacant→appointed→acting/active→expired/revoked; constitution: draft→approved→effective→superseded.

An acting official receives the explicit subset of authority, not blanket rights.

## 5. Команды, проверки и UX

### SZ-09-C01 — `Government.Appoint`

- Payload: `officeId:Id; candidateId:Id`.
- Предусловия и переход: Проверить право и срок; заменить holder.
- Граничное условие: Вакансия не дает всем полномочий.
- UI / проверяемый сценарий: Кабинет; уникальная должность имеет одного держателя.

### SZ-09-C02 — `Government.Amend`

- Payload: `draftId:Id; voteId:Id`.
- Предусловия и переход: Выполнить процедуру и версионировать полномочия.
- Граничное условие: Старые акты review, не удаляются.
- UI / проверяемый сценарий: Сравнение компетенций; архив голосований неизменен.

### SZ-09-C03 — `Government.Transition`

- Payload: `planId:Id`.
- Предусловия и переход: Фазовое изменение институтов через законное/сценарное событие.
- Граничное условие: Страна, казна и обязательства не исчезают.
- UI / проверяемый сценарий: Timeline; прежний countryId сохранен.

## 6. Межсистемные связи

- [06 Государства и преемственность](06_COUNTRIES_BORDERS_SUCCESSION.md)
- [10 Парламент и выборы](10_PARLIAMENT_ELECTIONS.md)
- [11 Законы, указы и программы](11_LAWS_DECREES.md)
- [12 Кабинет и AI-министры](12_CABINET_DELEGATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-09-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Конституционные процедуры и матрица полномочий

Модель государства data-driven: regime ID, authority matrix, институты, offices, срок мандата, appointment/vacancy procedure, constitutional amendment rules, parliamentary and judicial review constraints, autonomy scope. Различать head of state, head of government, cabinet office и орган голосования. Ни название режима, ни уровень поддержки автоматически не дают абсолютных прав. Проверка юрисдикции до расходования средств. Если мод вводит новый режим, он должен предоставить полную схему обязательных действий/компетенций либо явно запретить неподдерживаемые.
| Действие | Уполномоченный тип | Дополнительное условие |
|---|---|---|
| appoint minister | appointing office | срок, кандидат, исключительность |
| approve tax | law organ | кворум и effective instrument |
| execute appropriation | ministry | доступная статья и reserve |
| ratify international treaty | constitutional body | exact signed revision |
| grant regional autonomy | competent legal body | region scope |
| declare emergency game policy | eligible executive | bounded duration and review |
| amend constitution | special procedure | threshold and effective date |
| revoke delegation | granting office | future intent ACL |
Отдельные переменные approval, legitimacy, stability, corruption, civil liberties, autonomy имеют диапазоны и provenance. Легитимность не равна текущему избранию; стабильность не равна отсутствию кризиса. Измеримые последствия закона вычислять по событиям и фазам, не произвольный мгновенный bonus. Для любой шкалы хранить reason event, source domain, signed delta, expiry/decay. При отсутствии данных выдавать unknown. Смена режима через transition plan: proposed, vote/review, effective, migrate institutions/roles, revalidate pending drafts, archived constitution. Действующие правовые обязательства не удаляются автоматически; нужен review, amendment или sunset. Смена cabinet не аннулирует счета страны.
Вакансия и acting: временный holder получает subset полномочий, срок, issuer; при expiry автоматически прекращается grant, даже для подключенного клиента. Двойное назначение на уникальную должность отклоняется атомарно. В совместной игре игровая роль не идентична правительственной должности: клиент может действовать только если и серверная capability, и constitutional competence совпадают. Отзыв роли проверяется на новом запросе без изменения прошлых событий.
Тесты: неверный орган пытается утвердить налог; уход министра при pending закупке, обязательство сохраняется; acting срок истек; новая constitution с измененной процедурой без ретроспективного переписывания старых голосов; amendment с неправильной revision отклонен; независимый judicial review приостанавливает конкретный policy instrument, не уничтожает весь бюджет. UI кабинет: term, roles, authority, доступные commands, причины блокировки, timeline изменений и сравнение старой/новой версии.
