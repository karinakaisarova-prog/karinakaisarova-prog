# Карта аналитических проектов и унификации

> Рабочая карта существующих репозиториев. Цель — довести каждый проект до архитектуры и качества эталона Telecom. Работа ведётся внутри текущих репозиториев; исходные ноутбуки сохраняются.

## Правила работы

1. Telecom — эталон общей архитектуры и технического слоя.
2. Для каждого проекта сохраняются предметная логика, авторские функции, модели, расчёты, выводы и исходные материалы.
3. Уже созданные версии `v2` и `telecom_style` проверяются и доводятся до единой основной версии внутри того же репозитория.
4. Дубли сначала классифицируются. Удаление и перезапись файлов не выполняются автоматически.
5. Общие инструменты применяются как технический слой; они не заменяют предметные методы проекта.
6. Карта обновляется по фактическому состоянию файлов, а не по наличию слова `v2` в имени.

## Эталон и целевой поток

```mermaid
flowchart TD
    T["Telecom Churn Prediction<br/>эталон"] --> C["Общий технический слой"]
    C --> A["DatasetAuditor"]
    C --> E["EDAPlotter"]
    C --> L["Загрузка и проверка данных"]
    C --> R["Отчётность и визуализация"]
    A --> P["Аудит датасетов"]
    E --> P
    L --> P
    R --> P
    P --> V["Проектная версия в стиле Telecom"]
    V --> D["Сохранённая предметная логика"]
    V --> Q["Проверка результатов и качества"]
```

## Ментальная карта проектов

```mermaid
mindmap
  root((Унификация в стиле Telecom))
    Эталон
      telecom-churn-prediction
    Версия уже существует
      ab-test-results-analysis
      used-car-valuation-service
      taxi-demand-forecasting
      HR-analitics
      eda-spb-apataments-sales
      gofast-scooter-rental-analysis
      game-industry-insights
      startups-funding-analysis
      cow-milk-yield-prediction
      oil-well-location-selection
    Требуется унификация
      one-click-customer-activity
      wikishop-toxic-comments
    Требуется реализация
      marketplace-sales-analysis
    Проверить пересечение проектов
      games-industry-analysis
      Business-Metrics-Analysis-Saransk
      saransk-business-metrics-analysi
```

## Реестр проектов

| Проект | Существующий репозиторий | Что уже есть | Следующее действие |
|---|---|---|---|
| Эталон Telecom | [telecom-churn-prediction](https://github.com/karinakaisarova-prog/telecom-churn-prediction) | Основной ноутбук с общими классами и функциями | Использовать как эталон; проектную логику Telecom не переносить в другие проекты |
| A/B Test Results | [ab-test-results-analysis](https://github.com/karinakaisarova-prog/ab-test-results-analysis) | Исходный ноутбук и `ab_test_results_analysis_v2.ipynb` | Довести V2; проверить единый API и Phik fallback |
| Used Car Valuation | [used-car-valuation-service](https://github.com/karinakaisarova-prog/used-car-valuation-service) | Исходный, `_telecom_style` и `_v2` — по 82 ячейки | Свести полезные изменения в одну основную V2; проверить загрузчик, фильтрацию выбросов и модельный отчёт |
| Taxi Demand Forecasting | [taxi-demand-forecasting](https://github.com/karinakaisarova-prog/taxi-demand-forecasting) | Исходный, `_telecom_style` и `_v2` — по 102 ячейки | Свести полезные изменения в одну основную V2; сохранить временную валидацию и защиту от утечки |
| One Click Customer Activity | [one-click-customer-activity](https://github.com/karinakaisarova-prog/one-click-customer-activity) | Основной ноутбук, 130 ячеек; отдельная Telecom-версия в дереве не найдена | Унифицировать существующий ноутбук, сохранив SHAP, сегментацию и бизнес-метрики |
| HR Analytics | [HR-analitics](https://github.com/karinakaisarova-prog/HR-analitics) | Исходник в архиве, рабочий ноутбук и `_telecom_style` | Проверить Telecom-версию, сохранить обе ML-задачи и объяснить фильтрацию наблюдений |
| SPB Apartments | [eda-spb-apataments-sales](https://github.com/karinakaisarova-prog/eda-spb-apataments-sales) | Архив исходника, рабочий ноутбук и `_telecom_style` | Проверить версии, сохранить раздельные `data_clean` и `data_logic`, географическую обработку |
| GoFast | [gofast-scooter-rental-analysis](https://github.com/karinakaisarova-prog/gofast-scooter-rental-analysis) | Исходный ноутбук и `_telecom_style` | Проверить и завершить Telecom-версию с сохранением расчётов подписок и проверки гипотез |
| WikiShop | [wikishop-toxic-comments](https://github.com/karinakaisarova-prog/wikishop-toxic-comments) | Основной ноутбук; отдельная Telecom-версия в дереве не найдена | Унифицировать с адаптацией под NLP и классификацию текста |
| Games Industry | [game-industry-insights](https://github.com/karinakaisarova-prog/game-industry-insights) | Основной ноутбук и `_telecom_style` | Использовать как основную площадку для унификации; сверить с одноимённым проектом в другом репозитории |
| Startups Funding | [startups-funding-analysis](https://github.com/karinakaisarova-prog/startups-funding-analysis) | Исходный ноутбук и `_telecom_style` | Проверить и завершить Telecom-версию, сохранив финансовую предметную логику |
| Cow Milk Yield | [cow-milk-yield-prediction](https://github.com/karinakaisarova-prog/cow-milk-yield-prediction) | Исходный ноутбук и `_telecom_style` | Проверить и завершить Telecom-версию, сохранив регрессионную задачу |
| Oil Well Location | [oil-well-location-selection](https://github.com/karinakaisarova-prog/oil-well-location-selection) | Исходный ноутбук и `_telecom_style` | Проверить и завершить Telecom-версию, сохранив геологические ограничения и расчёт прибыли |
| Marketplace Sales | [marketplace-sales-analysis](https://github.com/karinakaisarova-prog/marketplace-sales-analysis) | В дереве найден README; ноутбук/реализация не найдены | Вернуться после завершения существующих проектов; сначала уточнить и восстановить уже существующие артефакты |
| Business Metrics Saransk | [saransk-business-metrics-analysi](https://github.com/karinakaisarova-prog/saransk-business-metrics-analysi) | README и аналитический отчёт | Сверить с одноимённым репозиторием, затем определить основной набор материалов |

## Проверка дублирования

Проверка выполнена по деревьям файлов, Git blob SHA и, для выбранных ноутбуков, по источникам ячеек.

| Пара / группа | Результат проверки | Решение для работы |
|---|---|---|
| Used Car: `_telecom_style` ↔ `_v2` | 82 ячейки в каждой версии; 70 источников ячеек совпадают, 12 отличаются | Содержательные дублирующие варианты. Сравнить 12 различий и собрать одну основную V2; вторую сохранить до завершения сверки |
| Taxi: `_telecom_style` ↔ `_v2` | 102 ячейки в каждой версии; 83 источника ячеек совпадают, 19 отличаются | Содержательные дублирующие варианты. Сравнить 19 различий и собрать одну основную V2; вторую сохранить до завершения сверки |
| Games: `games-industry-analysis` ↔ `game-industry-insights` | Одна предметная задача и близкие результаты, но ноутбуки различаются: 96 и 94 ячейки; совпадают 17 источников ячеек по позиции | Дублирование проекта на уровне репозиториев подтверждено по теме и содержанию. Основным для дальнейшей унификации считать `game-industry-insights`, где уже есть `_telecom_style`; второй оставить как исторический источник до сверки уникальных материалов |
| Saransk: `saransk-business-metrics-analysi` ↔ `Business-Metrics-Analysis-Saransk` | Одинаковая предметная задача, период, ключевые KPI и суммы; в первом есть аналитический отчёт, во втором — только README | Сильное пересечение / вероятный дубль проекта. Считать первый более полным источником; второй пока сохранить |
| A/B Test | Исходник и V2 имеют разные SHA и разный размер | Ожидаемая пара исходной и улучшенной версии, не дубль |
| HR, SPB Apartments | Исходники/архивы и Telecom-версии имеют разные SHA и разный объём | Ожидаемая пара версий, сохранять обе |
| GoFast, Startups, Cow Milk, Oil Well | Исходники и Telecom-версии имеют разные SHA и разный объём | Ожидаемая пара версий, сохранять обе |

**Важно:** точных побайтовых копий ноутбуков среди перечисленных файлов по проверенным SHA не обнаружено. Основная проблема — повторные почти одинаковые версии и два пересекающихся проекта в отдельных репозиториях. Автоматическое удаление не выполнялось.

## Единый контрольный список готовности

- [ ] Общие классы и функции соответствуют архитектуре Telecom и имеют согласованные интерфейсы.
- [ ] Загрузчики сохраняют исходные источники и правила конкретного проекта.
- [ ] Аудит данных read-only и не меняет таблицы и расчёты.
- [ ] EDA не дублируется и корректно маркирует используемые методы.
- [ ] Предметные функции проекта сохранены и реально используются.
- [ ] Разбиение данных соответствует задаче: случайное для обычной классификации/регрессии, хронологическое для временных рядов.
- [ ] Исключена утечка данных; метрики рассчитаны на корректных выборках.
- [ ] Итоговые выводы и отчёты согласованы с фактическим выполнением основной версии.
- [ ] Для проекта определена одна основная версия; промежуточные версии сохранены до сверки.

## Порядок выполнения

1. Завершить уже начатые версии A/B, Used Car и Taxi, одновременно свести дубли Used Car и Taxi.
2. Проверить и довести уже существующие Telecom-версии HR, SPB Apartments, GoFast, Games, Startups, Cow Milk и Oil Well.
3. Унифицировать One Click и WikiShop внутри их текущих репозиториев.
4. Сверить пересекающиеся Games и Saransk и определить единственные основные точки развития, сохранив историю.
5. Вернуться к Marketplace после завершения проектов с уже существующими ноутбуками.

