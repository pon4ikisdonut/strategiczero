# SZ-SPEC-10 — Парламент и выборы

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Партии, идеология, места, коалиции, issue salience, кворум, выборы и сроки; не случайные независимые голоса.

## 2. Модель и абстрактные формулы

yes≥approvalThreshold ∧ participation≥ceil(quorum×eligible); ties stable rule.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Party{id,platform,seats,approval}`
- `Legislature{id,term,seats,rules}`
- `Ballot{id,motion,eligible,choices,status}`
- `Coalition{id,members,agreement,validity}`

## 4. Состояния и инварианты

Election: scheduled→campaign→poll→certified→seated; ballot: open→closed→passed/rejected/noQuorum.

Abstention and absence represented separately; old chamber term ends under constitutional rules.

## 5. Команды, проверки и UX

### SZ-10-C01 — `Election.Schedule`

- Payload: `date:Date; rulesId:Id`.
- Предусловия и переход: Проверить полномочие и срок; создать кампанию.
- Граничное условие: Досрочные выборы отдельно отменяют старую.
- UI / проверяемый сценарий: Календарь; один активный цикл на орган.

### SZ-10-C02 — `Election.Certify`

- Payload: `id:Id; votes:Map`.
- Предусловия и переход: Проверить electorate; распределить места, остатки детерминированы.
- Граничное условие: Ничья по установленному правилу.
- UI / проверяемый сценарий: Результаты; сумма мест точна.

### SZ-10-C03 — `Parliament.Cast`

- Payload: `ballotId:Id; faction:Id; choice:Enum; seats:u32`.
- Предусловия и переход: Открытый ballot, места доступны; записать голос.
- Граничное условие: Изменение заменяет, не добавляет.
- UI / проверяемый сценарий: Таблица; 60+40 из 100 не превышает 100.

### SZ-10-C04 — `Parliament.Close`

- Payload: `ballotId:Id`.
- Предусловия и переход: Зафиксировать quorum/result, создать событие.
- Граничное условие: Недостаточный кворум не равен голосованию против.
- UI / проверяемый сценарий: Порог и причина; 40 при 50% не проходит.

## 6. Межсистемные связи

- [09 Конституция и правительство](09_GOVERNMENT_CONSTITUTION.md)
- [11 Законы, указы и программы](11_LAWS_DECREES.md)
- [32 Переговоры, ратификация и соблюдение](32_NEGOTIATION_RATIFICATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-10-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Парламент, электоральные правила и коалиции

Партийная модель: persistent party ID, issue vector, доступ к выборам, членство в коалиции, число мест, popular support и ideology tags из модов. Закон содержит issue salience и ожидаемые эффекты. AI фракции оценивает согласованность программы, coalition agreement, public support, стоимость/политический риск и специальные условия. Голосование не случайное независимо по каждому месту, а агрегированное решение с описанием. Не обещать точность реальной политической социологии.
Пример распределения 100 seats по синтетическим рейтинговым голосам A 45%, B 35%, C 20%; пропорциональный вариант дает 45/35/20, при пороге и округлении перераспределение по документированной схеме. В иных режимах seats может определять иной rule. Сохранять raw tallies, eligible votes, turnout, invalid/abstention и метод распределения. Quorum считается по eligible на момент открытия ballot, если правило не указывает иначе; yesThreshold по denominator выбранной процедуры. В case 100 eligible, 40 participate, 50% quorum — no quorum, даже если все 40 голосуют за.
| Тип решения | Правило | Особенность |
|---|---|---|
| обычный закон | simple majority при quorum | abstain отдельно |
| бюджет | rule по constitution | сроки и повторный ballot |
| изменение конституции | supermajority | отдельный threshold |
| ратификация | instrument-specific | signed hash |
| вотум доверия | regime rule | последствия cabinet |
| создание коалиции | согласие members | не принудительные голоса по всем вопросам |
Коалиционное соглашение: party IDs, срок, темы поддержки, распределение offices, procedure withdrawal, revision. Выход партии пересчитывает будущую опору и может инициировать вотум или выборы по конституции, не уничтожает уже принятый закон. Смена состава парламента не переписывает архив ballot. Досрочные выборы завершить/отменить прежний electoral cycle явно; schedule изменяется компетентным органом. Проект закона может вернуться на доработку; новая revision требует нового голосования.
UI: партийный список, distribution chart, календарь кампаний, coalition builder, motion queue, текст и hash, прогноз поддержки с confidence, фактический quorum, votes by faction, результат и legal effective date. Избирательный игровой результат имеет source/fiction для исторических стартов. После старта результаты контрфактические. Тесты: duplicate vote replaces allowed previous choice; not eligible party rejected; две фракции не используют одни и те же seats; ballot closes once; support estimate не равен итоговым голосам; отказ ratification leaves signed treaty not effective; tie resolved by explicit stable rule.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-10-G01 | 100 seats, quorum50%, 40 yes, 0 no. | Parliament.Close. | NoQuorum, не Passed, причина отображена. |
| SZ-10-G02 | Factions A60 B40, A cast60 yes, повтор changes to abstain. | Close with B40 no. | A seats counted once, abstain distinct, total100. |
| SZ-10-G03 | Coalition A45/B35, C20; B withdraw. | Future vote и просмотр archive. | Coalition support45, старый ballot result unchanged. |
| SZ-10-G04 | Election with equal remainder in seat assignment. | Certify twice same rules/seed. | Stable deterministic tie-break, assigned seats exact. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-10-P01: Election.Schedule

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "date": "2000-02-29",
  "rulesId": "fixture:election_schedule_rulesid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-10-P01-01 | `date: Date` | ISO YYYY-MM-DD; valid Gregorian date; campaign range when relevant | MISSING_FIELD | `2100-02-29` → INVALID_DATE; `2222-13-01` → INVALID_DATE | — |
| SZ-10-P01-02 | `rulesId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:election_schedule_rulesid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-10-P02: Election.Certify

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "id": "fixture:election_certify_id_existing",
  "votes": {
    "fixture:party_a": 60,
    "fixture:party_b": 40
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-10-P02-01 | `id: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:election_certify_id_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-10-P02-02 | `votes: Map` | bounded string-keyed object with action-specific typed values | MISSING_FIELD | `[]` → BAD_TYPE; `{"unknown":null}` → UNKNOWN_FIELD or BAD_VALUE | Vote counts integral and bounded by electorate/seats. |

### SZ-10-P03: Parliament.Cast

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "ballotId": "fixture:parliament_cast_ballotid_existing",
  "faction": "fixture:parliament_cast_faction_existing",
  "choice": "yes",
  "seats": 10
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-10-P03-01 | `ballotId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:parliament_cast_ballotid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-10-P03-02 | `faction: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:parliament_cast_faction_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-10-P03-03 | `choice: Enum` | closed registry enum, case-sensitive; declared allowed values yes, no, abstain | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |
| SZ-10-P03-04 | `seats: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | — |

### SZ-10-P04: Parliament.Close

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "ballotId": "fixture:parliament_close_ballotid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-10-P04-01 | `ballotId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:parliament_close_ballotid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

