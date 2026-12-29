<!-- README:layout:v2 -->

# DSH Plugin Radar

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README-zh-TW.md">繁體中文</a> ·
  <a href="README-en.md">English</a> ·
  <a href="README-fr.md">Français</a> ·
  <strong>Русский</strong> ·
  <a href="README-es.md">Español</a> ·
  <a href="README-pt.md">Português</a> ·
  <a href="README-de.md">Deutsch</a> ·
  <a href="README-ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/banner-radar.jpg" width="720" alt="DSH Plugin Radar: поиск, проверка и отслеживание экосистемы плагинов">
</p>

**Находите плагины DSH, изучайте записи о совместимости и подключайте данные экосистемы к своим инструментам.**

DSH Plugin Radar непрерывно собирает кандидаты плагинов, объединяет записи о совместимости и публикует удобный каталог и машиночитаемые данные. Используйте его для поиска плагинов или интеграции в собственный маркетплейс, инструменты или списки сообщества.

**[Открыть каталог](https://adamplatin123.github.io/dsh-plugin-radar/)** · **[Подключить данные](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md)** · **[Зарегистрировать плагин](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)**

## Выберите точку входа

| Что вы хотите сделать | С чего начать |
|---|---|
| Найти подходящий плагин | [Сайт Radar](https://adamplatin123.github.io/dsh-plugin-radar/) — просмотр, фильтрация, подборки и наборы |
| Посмотреть подборки и наборы | [Каталог подборок и наборов](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/catalog-highlights.md), курируемый вручную |
| Читать полные записи на GitHub | [Полный каталог](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS-ALL.md) и [каталог по категориям](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/catalog/all) |
| Интегрировать данные совместимости | [API данных и семантика](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md) |
| Добавить плагин или исправить запись | [Реестр сообщества](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md) и [Issues](https://github.com/AdamPlatin123/dsh-plugin-radar/issues) |
| Изучить или поддерживать Radar | [Публичный движок](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/engine) и [архитектура](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) |

## Состояние данных

<!-- AUTO:summary:START -->

Снимок: `20261105T070000Z` · Время снимка: 2026-11-05 15:00:02 UTC+8. Эта сводка автоматически сгенерирована по агрегированным результатам объединённых снимков.

| Каталог с дедупликацией по репозиториям | Количество |
|---|---:|
| Всего записей | 13,663 |
| Совместимые | 8,636 |
| Несовместимые | 3,479 |
| На проверке | 1,482 |
| Не протестированные | 66 |

Сумма четырёх категорий равна общему числу записей в каталоге. Счётчики мониторинга (исчезнувшие репозитории, неоднозначные адреса) ведутся отдельно в [эндпоинте статуса данных](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json). Подробные доказательства тестов по версиям для каждой записи пока опубликованы не полностью.

<!-- AUTO:summary:END -->

## Как понимать записи о совместимости

Публичный каталог объединяет несколько исторических прогонов; статусы служат сигналом для фильтрации, и их нужно сопоставлять с инструкциями по установке самого плагина и его текущей версией.

| Статус | Как трактовать |
|---|---|
| Совместим | В объединённых записях есть подтверждение работы на уровне запуска; конкретную версию и условия проверяйте по тестовым данным |
| Несовместим | В объединённых записях зафиксирован сбой на уровне запуска; статус может измениться после обновления автором или смены окружения |
| На проверке | Окончательного вердикта пока нет; возможны проблемы тестовой среды или конфликт записей |
| Не протестирован | Нет покрытия тестами на уровне запуска |

Публичный плоский каталог пока не содержит для каждой записи полный commit плагина, проверенную версию, время и логи. Глобальные указатели версий не заменяют поэкземплярных доказательств, а исторический статус «совместим» не означает проверку на новейшей версии DSH.

Сначала изучите инструкции по установке, правам доступа и удалению в оригинальном репозитории, проведите минимальную проверку в тестовой среде и сохраните путь отката. Вердикт уровня запуска не является полным функциональным, производительным или аудитом безопасности.

## Принцип работы

Radar объединяет результаты производственного тестирования, исторические базы и заявки сообщества в единую модель агрегации, из которой генерируются каталоги, JSON API и сайт. Ручные подборки, наборы и дополнительные метаданные дополняют витрину; записи из реестра сообщества без тестового покрытия попадают со статусом «не протестирован».

```mermaid
flowchart TB
    subgraph Production["Производственный конвейер · Репозиторий организации"]
        direction LR
        Discover["Поиск кандидатов<br/>GitHub + npm"]
        Test["Изолированная установка и проверка<br/>Тестовый движок закрыт"]
        Snapshot["Снимки вердиктов по циклам"]
        Discover --> Test --> Snapshot
    end

        History["Зеркальные снимки<br/>Историческая база"]
        Register["Реестр PR сообщества"]
        Identity["Сопоставление репозиториев<br/>Переименования · Аудит ссылок<br/>Обновление звёзд"]
        Canonical["Публичный движок агрегации<br/>Нормализация · Дедупликация<br/>Арбитраж конфликтов"]
        History --> Canonical
        Register -->|"Непокрытые записи → не протестированы"| Canonical
        Identity --> Canonical

        Catalog["Каталог Markdown<br/>Полный список<br/>По категориям"]
        Export["Публичный JSON<br/>Статистика по 4 группам<br/>Построчная сверка"]
        Curated["Дополнение витрины<br/>Подборки · Наборы<br/>Метаданные"]
        Bake["Сборка данных сайта<br/>Полные детали<br/>Фильтр совместимых по умолчанию"]
        Export --> Bake
        Curated --> Bake

    Production -->|"Синхронизация: Org → Этот репо"| History
    Production ~~~ Register
    Production ~~~ Identity
    Canonical --> Catalog
    Canonical --> Export
    Canonical -->|"Категории и мониторинг"| Bake
    Catalog --> Readers["Пользователи<br/>Контрибьюторы"]
    Bake -->|"Сайт Pages"| Readers
    Catalog ~~~ Bake
    Bake ~~~ Consumers
    Export --> Consumers["Маркетплейсы<br/>Внешние инструменты"]

    classDef source fill:#eff6ff,stroke:#7aa7e3,color:#163a65
    classDef private fill:#fff3ed,stroke:#da916e,color:#743d24
    classDef core fill:#e8f8f8,stroke:#29a4aa,color:#12535b,stroke-width:2px
    classDef output fill:#f0f4ff,stroke:#879cda,color:#24396d
    classDef audience fill:#f5f6f8,stroke:#a3adbc,color:#334155
    class Discover,Snapshot,History,Register,Identity,Curated source
    class Test private
    class Canonical core
    class Catalog,Export,Bake output
    class Readers,Consumers audience
```

Движки обнаружения, агрегации, рендеринга и распространения открыты. Производственный движок тестирования на уровне запуска пока не открыт, поэтому полное воспроизведение тестов зависит от производственной инфраструктуры.

Разделение двух репозиториев: [конвейер организации](https://github.com/Zhidao-Lab-OSS/awesome-dsh-plugins) формирует снимки, а [данный репозиторий](https://github.com/AdamPlatin123/dsh-plugin-radar) содержит реестр сообщества, публичный движок, зеркала данных и сайт.

Подробнее: [Обзор и дорожная карта](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/overview.md) · [Архитектура](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) · [Контракты данных](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/data-contracts.md)

## Подключение данных экосистемы

Публичные статические JSON-эндпоинты не требуют ключей API; рекомендуется кэшировать данные на стороне клиента, а доступность зависит от хостинга GitHub.

- [Состояние данных: указатель снимка и статистика](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json)
- [Детали плагинов: репозиторий, вердикт, звёзды и описание](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json)

При постоянной интеграции рекомендуется:

- **Единый кэш**: обновляйте в фоне начиная с интервала раз в 15 минут со случайным разбросом; используйте условные запросы с HTTP `ETag`.
- **Ограниченные повторы**: задавайте таймауты и экспоненциальную задержку при временных сбоях сети, лимитах или ошибках сервера (до 3 попыток); учитывайте заголовок `Retry-After`.
- **Сохранение рабочих данных**: заменяйте кэш только после валидации новых данных; при ошибке продолжайте отдавать последний удачный снимок, показывая дату данных и статус обновления.
- **Масштабирование через свой кэш**: при высокой нагрузке отдавайте трафик пользователей из собственного кэша или зеркала.

Ниже показан минимальный пример чтения с таймаутом; рабочие интеграции должны добавить кэширование и откат.

```python
import json
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json"
with urlopen(url, timeout=20) as response:
    records = json.load(response)["plugins"]
verdict_by_repo = {record["repo"].lower(): record["verdict"] for record in records}
```

Сначала проверяйте компактный файл статуса для обнаружения обновлений; проверяйте файл деталей независимо, не полагаясь только на неизменность идентификатора снимка. При необходимости строгой согласованности между файлами фиксируйте один и тот же полный SHA коммита Git и сверяйте суммы по категориям. Зеркала могут отставать, поэтому сверяйте дату данных при смене источника.

Эти меры снижают число лишних запросов и смягчают краткие сбои, но не защищают от всех классов атак. Данные сайта Radar упаковываются на этапе сборки, поэтому временная недоступность публичного JSON обычно не мешает просмотру развёрнутого сайта.

Поля, кэширование, откат и атрибуция описаны в [полной документации API](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md).

## Участие и поддержка

- **Зарегистрировать плагин**: добавьте тему `dsh-plugin` к публичному репозиторию или отправьте PR в [реестр сообщества](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md).
- **Исправить вердикт**: откройте [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) с URL репозитория, версией плагина, версией DSH и воспроизводимыми логами.
- **Поддержка движка**: см. [руководство по движку](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/engine/README.md).
- **Поддержка каталога или сайта**: см. [правила каталогизации](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/CATALOGING.md), [документацию сайта](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/site.md) и [руководство по эксплуатации](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/RUNBOOK.md).

## Сообщество

На [dshfind.com](https://dshfind.com) доступны материалы для изучения DSH, маркетплейс плагинов и ресурсы сообщества.

Авторы, мейнтейнеры и пользователи могут присоединиться к группе WeChat «DSH-Plugins Community Group 3»:

<a href="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png"><img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png" width="330" alt="QR-код WeChat группы DSH-Plugins Community Group 3, обновлён 2026-10-16, действителен до 2026-10-23"></a>

Обновлено **2026-10-16**. На изображении указан срок действия до **2026-10-23**; если код истёк, свяжитесь с администратором группы. Нажмите на изображение, чтобы открыть оригинал.

## Лицензия и благодарности

Код и данные распространяются под [лицензией MIT](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/LICENSE). При цитировании данных рекомендуется указывать DSH Plugin Radar и соответствующий идентификатор снимка.

Это проект сообщества, не связанный официально с DeepSeek; записи и подборки не являются официальным одобрением. Спасибо авторам плагинов, контрибьюторам и сообществу DSH.

Отдельная благодарность участникам закрытого бета-тестирования DSH за отзывы, практические проверки плагинов и отчёты об ошибках.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/dsh-miji-heying.png" width="720" alt="Групповое фото участников закрытого бета-теста DSH (неполный список)">
</p>

*Групповое фото участников закрытого бета-теста DSH · Охватывает лишь часть участников и не является полным списком контрибьюторов.*

Если вы хотите добавить публичное упоминание или уточнить благодарности, напишите нам через [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) или PR.
