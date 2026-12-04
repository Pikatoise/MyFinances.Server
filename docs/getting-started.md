# MyFinances.Server setup and usage

## Getting Started

> The default branch `dev` at `78a08e6` fails to build. AutoMapper 15.1.4 conflicts with the pinned IdentityModel version (`NU1605`), and the previous `AddAutoMapper` overload no longer compiles (`CS1503`). For the local walkthrough, a temporary copy aligned `Microsoft.IdentityModel.Tokens` and `System.IdentityModel.Tokens.Jwt` to `8.14.0` and supplied the configuration delegate required by `AddAutoMapper`.

Install Git, an SDK that can build .NET 8 projects, the ASP.NET Core 8 runtime, and PostgreSQL. The local verification used Windows, PowerShell and PostgreSQL 15.15. Create an empty local database and a role with permission to apply migrations in it. Set the environment variables listed under [Configuration](#configuration) in your PowerShell session before launching.

```powershell
git clone https://github.com/Pikatoise/MyFinances.Server.git
cd MyFinances.Server
```

In the local test copy, pin both IdentityModel packages to `8.14.0` in [MyFinances.Application.csproj](../MyFinances.Application/MyFinances.Application.csproj). In [DependencyInjection.cs](../MyFinances.Application/DI/DependencyInjection.cs), use `services.AddAutoMapper(_ => { }, Assembly.GetExecutingAssembly());`. Then build and launch the API.

```powershell
dotnet build MyFinances.Api/MyFinances.Api.csproj -c Release
cd MyFinances.Api
dotnet ./bin/Release/net8.0/MyFinances.Api.dll --urls http://127.0.0.1:51839
```

Once running, the service displays Swagger UI at [http://127.0.0.1:51839/](http://127.0.0.1:51839/).

## Configuration

- `ConnectionStrings__postgresql` holds a semicolon-separated connection string. Include `Host=127.0.0.1`, `Port`, `Database`, `Username`, and `Password` for the local database and role you created.
- `Jwt__Issuer` and `Jwt__Audience` identify tokens issued by the server. For local testing, use `myfinances-demo` for both and leave `Jwt__Authority` unset for local signature validation. Set `Jwt__JwtKey` to an independently generated signing key of at least 32 bytes. Set `Jwt__Lifetime` in minutes and `Jwt__RefreshTokenValidityInDays` in days, for example `15` and `7`.
- `Fixer__BaseAddress`, `Fixer__AccessKey`, `Fixer__Symbols`, and `Fixer__Format` are required at startup. Set the base URL with a trailing slash, use `RUB,USD` for the symbols and `1` for the format. For offline rate testing, use a local HTTP stub that serves `GET /latest` with `success: true` and numeric `RUB` and `USD` entries under `rates`. Use a dummy key with the stub. Supply your own Fixer key when configuring the live provider.

## Usage

1. In Swagger UI, call `POST /api/Auth/register` with a fictional login, password, and matching `passwordConfirm`. Call `POST /api/Auth/login`, copy `data.accessToken` into **Authorize**, and save `data.userId` for the next call.
2. With the new account, call `POST /api/Period/add/{userId}` once and use the returned `data.id` as `periodId`. For `typeId`, use an existing category from `GET /api/OperationType`. If the list is empty, insert a fictional category into your isolated database with `INSERT INTO "OperationType" ("IconSrc", "CreatedAt") VALUES ('ic_products.svg', now());`, then list categories again.
3. Call `POST /api/Operation/add` twice with `periodId`, `typeId`, `title`, and `amount`. Use `12000` for income and `-1450` for an expense.

The verified request used period ID `1`. Substitute your own ID and assign the access token from login to `$accessToken` in your PowerShell session.

```powershell
curl.exe -H "Authorization: Bearer $accessToken" http://127.0.0.1:51839/api/Period/profitOf/1
```

```json
{"data":10550,"isSuccess":true,"failure":null}
```
