# SZ-SPEC-09 — Конституция и правительство

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Режим, лидер, ведомства, парламент, суд, автономия, гражданские свободы, коррупция и легитимность. Законность отделена от популярности.

## 2. Модель и абстрактные формулы

L'=clamp(L+effects−unmetCommitments,0,100); jurisdiction via authorityMatrix.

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

Критерий готовности: проверены тесты SZ-09-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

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

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-09-G01 | Министр науки без налоговой компетенции. | Попытка Law.Approve tax. | Отказ jurisdiction; draft, money, tax unchanged. |
| SZ-09-G02 | Одна должность vacant; два назначения same revision. | Government.Appoint candidate A then B. | Первое принято, второе stale/occupied; единственный holder. |
| SZ-09-G03 | Acting official срок до T; pending advice submitted до T, execute после. | Advance T and approve. | Повторная проверка отклоняет; ранее executed remains. |
| SZ-09-G04 | Конституция rev1, закон действующий; rev2 меняет процедуру. | Amend и открыть историю. | Rev1 архив; старое голосование не переписано, действующий закон review. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-09-P01: Government.Appoint

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "officeId": "fixture:government_appoint_officeid_existing",
  "candidateId": "fixture:government_appoint_candidateid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-09-P01-01 | `officeId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:government_appoint_officeid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-09-P01-02 | `candidateId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:government_appoint_candidateid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-09-P02: Government.Amend

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "draftId": "fixture:government_amend_draftid_existing",
  "voteId": "fixture:government_amend_voteid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-09-P02-01 | `draftId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:government_amend_draftid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-09-P02-02 | `voteId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:government_amend_voteid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-09-P03: Government.Transition

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "planId": "fixture:government_transition_planid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-09-P03-01 | `planId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:government_transition_planid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

