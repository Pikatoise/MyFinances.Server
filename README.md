<p align="center"><strong>English</strong> | <a href="README.ru.md">Русский</a></p>

<h1 align="center">MyFinances.Server</h1>
<p align="center">An API for tracking income, expenses, and spending plans in MyFinances.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="MIT license for original source code"></a>
  <img src="https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&amp;logo=dotnet&amp;logoColor=white" alt=".NET 8">
</p>
<p align="center"><a href="#features">Features</a> · <a href="#documentation">Documentation</a></p>

## Overview

The server stores accounts and personal finance records in PostgreSQL. It provides the API for [MyFinances.Android](https://github.com/Pikatoise/MyFinances.Android) and serves category icons as static files. GitHub has no published releases.

## Features

- Register and sign in, validate a JWT access token, and refresh a session.
- Record categorized income and expenses, filter transactions by period, category or income/expense, and query monthly net totals and category sums.
- Create, edit, complete, and delete spending plans.
- Read USD and EUR rates against RUB from a PostgreSQL cache that is refreshed through Fixer.
- Manage roles, operation categories, and category associations through administrator endpoints.

## Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet,postgres,docker&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet,postgres,docker&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,docker&amp;theme=light" alt="C#, .NET, PostgreSQL, and Docker">
</picture>

## Technical Highlights

### Database migrations

ASP.NET Core controllers call application services, which use Entity Framework Core and Npgsql for persistence. At startup, the API applies migrations when it can connect to PostgreSQL. The initial migration creates the schema and seeds the `User` and `Admin` roles. Transaction and plan examples need an operation category in addition to that seed data.

## Documentation

- [Getting started, configuration, and usage](docs/getting-started.md)
- [Local Swagger UI](http://127.0.0.1:51839/) and [OpenAPI v1 JSON](http://127.0.0.1:51839/swagger/v1/swagger.json) are served by the running API.
- [Application workflow diagram](Application%20workflow%20diagram.drawio) opens in a draw.io editor.

## License

The original source code and documentation are licensed under the [MIT License](LICENSE). The twelve SVGs in [`wwwroot/images`](MyFinances.Api/wwwroot/images) carry Font Awesome Pro 6.4.2 commercial notices. Reuse terms for `germanuk.png` are undocumented. Third-party dependencies retain their own licenses. [Font Awesome license](https://fontawesome.com/license)

AutoMapper 15.1.4 is offered under RPL 1.5 or a separate license agreement. Review the applicable terms before distributing a build. [AutoMapper license](https://github.com/LuckyPennySoftware/AutoMapper/blob/v15.1.4/LICENSE.md)

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
