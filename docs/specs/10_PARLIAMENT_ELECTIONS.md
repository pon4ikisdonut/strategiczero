# SZ-SPEC-10 — Парламент и выборы

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Партии, идеология, места, коалиции, issue salience, кворум, выборы и сроки; не случайные независимые голоса.

## 2. Модель и абстрактные формулы

yes≥approvalThreshold ∧ participation≥ceil(quorum×eligible); ties stable rule.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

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

Критерий готовности: все SZ-10-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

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
