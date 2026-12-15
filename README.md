### Привет! Я Евгений — пишу на Python и автоматизирую то, с чем работаю

По основной работе я водитель-экспедитор. Компьютеры приходится
диагностировать на месте, где нет ни интернета, ни установленных утилит, —
так появился мой первый серьёзный проект. Код для меня — способ решить
конкретную задачу и довести её до релиза, поэтому все проекты ниже не
«учебные тудушки», а инструменты с реальным пользователем.

**Ищу роль:** Python-разработчик (backend / автоматизация) или инженер
автоматизации.

## Что посмотреть в первую очередь

### 1. [pc-diag](https://github.com/progerman666/pc-diag) — диагностика Windows за минуту

Портативная утилита (exe, офлайн, read-only): SMART-здоровье дисков,
Event Log, сеть, службы, топ процессов — один отчёт с выводами «что не так
и что с этим делать». Сайт проекта: https://pc-diag.ru

- **Стек:** Python 3.11, psutil, WMI/PowerShell, `smartctl`, customtkinter,
  PyInstaller, Inno Setup, GitHub Actions, pytest
- **Что показывает уровень:** 15+ детерминированных правил, 66 pytest-тестов
  (включая граничные значения), CI на каждый push, автосборка релиза по
  тегу, опциональное LLM-объяснение находок (локальная Ollama / Anthropic)
- **Реальный пользователь:** использую сам в выездной диагностике

### 2. [telegram-bot-dwh](https://github.com/progerman666/telegram-bot-dwh) — ETL-пайплайн и мини-DWH

Заявки из Telegram-бота превращаются в аналитические витрины:
Python ETL → Greenplum → dbt → Airflow.

- **Стек:** Python, SQL, Greenplum, dbt, Apache Airflow, Docker Compose
- dbt-тесты качества данных, слои DWH (staging → marts), в разработке —
  text-to-SQL copilot на локальной LLM с валидацией и safe-executor

### 3. [url-shortener](https://github.com/progerman666/url-shortener) — сервис коротких ссылок на Go

REST API + Postgres + Docker Compose: клики пишутся асинхронно
(каналы + воркер, батчами), graceful shutdown, тесты.

**Ещё в профиле:** [market-sniper](https://github.com/progerman666/market-sniper) —
браузерное расширение MV3 для продавцов Яндекс Маркета (оценка прибыли
товара прямо на карточке) + сайт с калькулятором прибыли, PHP API и
Cloudflare Worker для платежей и лицензий.

## Стек

Python · SQL · dbt · Airflow · Docker · Git / GitHub Actions · pytest ·
Go (базово) · JavaScript · WMI / Windows API

## Контакты

- Проект pc-diag: https://pc-diag.ru
- Email: goinslims@gmail.com
