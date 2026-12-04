<p align="center"><a href="README.md">English</a> | <strong>Русский</strong></p>

<h1 align="center">MyFinances.Server</h1>
<p align="center">API для учёта доходов, расходов и планирования трат в MyFinances.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Лицензия MIT для оригинального исходного кода"></a>
  <img src="https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&amp;logo=dotnet&amp;logoColor=white" alt=".NET 8">
</p>
<p align="center"><a href="#возможности">Возможности</a> · <a href="#документация">Документация</a></p>

## О проекте

Сервер хранит учётные записи и личные финансовые данные в PostgreSQL. Он предоставляет API для [MyFinances.Android](https://github.com/Pikatoise/MyFinances.Android) и отдаёт иконки категорий как статические файлы. На GitHub нет опубликованных релизов.

## Возможности

- Регистрация и вход, проверка JWT-токена доступа и обновление сессии.
- Учёт доходов и расходов по категориям, фильтрация операций по периоду, категории или признаку дохода либо расхода, расчёт месячного баланса и сумм по категориям.
- Создание, редактирование, завершение и удаление планов расходов.
- Получение курсов USD и EUR к рублю из кеша PostgreSQL, который обновляется через Fixer.
- Управление ролями, категориями операций и их ассоциациями через административные эндпоинты.

## Технологии

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet,postgres,docker&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet,postgres,docker&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,docker&amp;theme=light" alt="C#, .NET, PostgreSQL и Docker">
</picture>

## Технические решения

### Миграции базы данных

Контроллеры ASP.NET Core вызывают сервисы приложения, которые сохраняют данные через Entity Framework Core и Npgsql. При запуске API применяет миграции, если PostgreSQL доступна. Начальная миграция создаёт схему и добавляет роли `User` и `Admin`. Для примеров с операциями и планами также понадобится категория операций.

## Документация

- [Быстрый старт, конфигурация и использование (EN)](docs/getting-started.md)
- Запущенный API предоставляет [локальный Swagger UI](http://127.0.0.1:51839/) и [OpenAPI v1 в формате JSON](http://127.0.0.1:51839/swagger/v1/swagger.json).
- [Диаграмму работы приложения](Application%20workflow%20diagram.drawio) можно открыть в редакторе draw.io.

## Лицензия

Оригинальный исходный код и документация распространяются по [лицензии MIT](LICENSE). Двенадцать SVG в [`wwwroot/images`](MyFinances.Api/wwwroot/images) содержат уведомления о коммерческой лицензии Font Awesome Pro 6.4.2. Условия повторного использования `germanuk.png` не задокументированы. Сторонние зависимости сохраняют собственные лицензии. [Лицензия Font Awesome](https://fontawesome.com/license)

AutoMapper 15.1.4 распространяется по RPL 1.5 или отдельному лицензионному соглашению. Перед распространением сборки проверьте применимые условия. [Лицензия AutoMapper](https://github.com/LuckyPennySoftware/AutoMapper/blob/v15.1.4/LICENSE.md)

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
