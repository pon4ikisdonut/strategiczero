# SZ-SPEC-12 — Кабинет и AI-министры

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Мандаты, бюджет, приоритет, автономия, вето и уведомления. Рекомендация не расходует средства.

## 2. Модель и абстрактные формулы

available=appropriation−spent−reserved; score=benefit−cost−risk.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Ministry{id,domain,office,mandate}`
- `Delegation{id,actor,capabilities,budget,expiry}`
- `Advice{id,command,reason,impact,status}`

## 4. Состояния и инварианты

Advice: proposed→pending→approved/vetoed/expired→executed/rejected; delegation active→revoked/expired.

Revocation stops new actions but not already accepted production obligations.

## 5. Команды, проверки и UX

### SZ-12-C01 — `Cabinet.SetMandate`

- Payload: `ministryId:Id; goals:Map; actions:Set`.
- Предусловия и переход: Право назначения, ограниченный scope.
- Граничное условие: Нельзя делегировать отсутствующее право.
- UI / проверяемый сценарий: Карточка министра; science не подписывает treaty.

### SZ-12-C02 — `Cabinet.Propose`

- Payload: `ministryId:Id; intent:Typed`.
- Предусловия и переход: Сохранить объяснение и estimated impact.
- Граничное условие: Устаревшая смета помечается.
- UI / проверяемый сценарий: Очередь советов; proposal не меняет ledger.

### SZ-12-C03 — `Cabinet.Approve`

- Payload: `adviceId:Id; rev:u32`.
- Предусловия и переход: Повторная validation, отправить обычную команду.
- Граничное условие: Resource shortfall отклоняет.
- UI / проверяемый сценарий: Подтверждение; при closed budget нет минуса.

### SZ-12-C04 — `Cabinet.Veto`

- Payload: `adviceId:Id`.
- Предусловия и переход: До commit; отменить pending advice.
- Граничное условие: Выполненная команда не отменяется вето.
- UI / проверяемый сценарий: Таймер; гонка approve/veto имеет один результат.

## 6. Межсистемные связи

- [09 Конституция и правительство](09_GOVERNMENT_CONSTITUTION.md)
- [11 Законы, указы и программы](11_LAWS_DECREES.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [34 Боты и планирование](34_AI_BOTS.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-12-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Мандаты, бюджеты, объяснения и делегирование

Каждое ведомство имеет domainId, holderOfficeId, active mandate revision, список allowed actions, финансовый потолок, policy for autoApprove, срок и цели. Player может выбрать manual, advise-only, bounded-auto и fully delegated within law. Последнее не значит неограниченная власть: все ограничения остаются. Мандат может быть scoped регионом, конкретной статьей, временным диапазоном, типом команды и единичным лимитом. Роль совместной игры ограничивается пересечением grant и mandate. Не создавать отдельный экономический ledger для AI.
| Министерство | Типовые предложения | Доступные показатели |
|---|---|---|
| Finance | tax reform, debt service, appropriations | cash, debt, approved budget |
| Industry | line setup, queue priorities, maintenance | BOM, stocks, labor, energy |
| Science | research project/start/pause | tech DAG, labs, grants |
| Foreign affairs | consultations, draft treaties | relations, authorized proposals |
| Social policy | services, education, aid | cohort aggregates |
| Abstract command | generic training, resupply, relief | allowed unit game indices |
Рекомендация содержит proposed typed command, estimated range, resource requirement, constraints, alternative actions, reason code, expiry, basisRevision. Forecast не изменяет мир. В режиме autoApprove совет сразу может submit в bus после повторной проверки; новые права не наследуются из старого proposal. Если пользователь запретил отдельную action, recommendation unavailable. Если budget exhausted, AI получает отказ и объясняет альтернативу. Вето действительно до commit по игровому сроку; пауза может оставлять окно принятия решения. Одновременное autoApprove/veto разрешается по phase/sequence. Никакой rewind после accepted event; исправление отдельной command.
Арбитраж конкурирующих министерств: каждое подает запрос на appropriation/physical reserve, centralized allocation rule использует configured priority и stable ID. Два кабинета не могут независимо зарезервировать один склад. Снижение лимита ниже уже committed/reserved obligations отклонить или требуется отдельный plan. Отзыв mandate не отменяет оплаченный завод, но прекращает новые intents и перепроверяет pending advice. В журнале сохранены actorId, ministryId, mandateVersion и role grant.
Сценарий: Industry предлагает две линии по 70 при доступной статье 100, Finance выбирает 70 и отклоняет 30 shortage. В manual mode действие требует approval. Между proposal и approval выросла цена сырья, validator пересчитывает и возвращает reason. Cabinet.Veto после accepted command не возвращает деньги автоматически. Reconnect человека отбирает соответствующий controller у AI; pending bot intents перепроверяются. UI dashboard: цели и лимиты каждому министру, список активных дел, очередь advice, стоимость/альтернативы/почему, veto deadline, история и ручной takeover. Отдельно тестировать делегирование экономики в Command и сил в Statecraft.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-12-G01 | Industry and Science each request70 from common100 appropriation. | Approve concurrent advice. | Only feasible allocation per priority; no 140 committed. |
| SZ-12-G02 | Advisor quoted recipe cost50, later price80, budget60. | Approve advice. | Revalidate and reject shortage; new quote shown. |
| SZ-12-G03 | Veto and autoApprove at same tick, sequence known. | Execute both in recorded order. | One final disposition; veto never retroactively undoes accepted action. |
| SZ-12-G04 | Delegation revoked while AI has pending task and one paid order. | Revoke, submit pending command. | Pending denied, paid order persists, new controller explicit. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-12-P01: Cabinet.SetMandate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "ministryId": "fixture:cabinet_setmandate_ministryid_existing",
  "goals": {
    "prosperity": "0.7",
    "science": "0.3"
  },
  "actions": [
    "Law.Draft"
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-12-P01-01 | `ministryId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:cabinet_setmandate_ministryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-12-P01-02 | `goals: Map` | bounded string-keyed object with action-specific typed values | MISSING_FIELD | `[]` → BAD_TYPE; `{"unknown":null}` → UNKNOWN_FIELD or BAD_VALUE | — |
| SZ-12-P01-03 | `actions: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["Law.Draft","Law.Draft"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |

### SZ-12-P02: Cabinet.Propose

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "ministryId": "fixture:cabinet_propose_ministryid_existing",
  "intent": {
    "kind": "Production.Enqueue",
    "payload": {
      "lineId": "fixture:line",
      "recipeRef": "fixture:recipe",
      "qty": "4"
    }
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-12-P02-01 | `ministryId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:cabinet_propose_ministryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-12-P02-02 | `intent: Typed` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |

### SZ-12-P03: Cabinet.Approve

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "adviceId": "fixture:cabinet_approve_adviceid_existing",
  "rev": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-12-P03-01 | `adviceId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:cabinet_approve_adviceid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-12-P03-02 | `rev: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | Compare against consistent authoritative revision; older valid integer may still be STALE_REVISION. |

### SZ-12-P04: Cabinet.Veto

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "adviceId": "fixture:cabinet_veto_adviceid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-12-P04-01 | `adviceId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:cabinet_veto_adviceid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

