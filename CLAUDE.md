# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

SimpleAccess is a lightweight ADO.NET-style ORM published as NuGet packages (`SimpleAccess.SqlServer`, `SimpleAccess.SQLite`, etc.). It offers two layers: a thin "SimpleAccess" command executor per database (`ExecuteNonQuery`, `ExecuteScalar<T>`, `ExecuteEntity<T>`, `ExecuteDynamic`, `ExecuteReader`, ...) and an optional repository layer on top of it (CRUD, `Find`/`FindAll` with lambda expressions, paging, aggregates). User docs live at https://simpleaccessorm.com; the roadmap is in `README.md`.

## Commands

Everything is under `Source/`; the solution is `Source/SimpleAccess.sln`.

```powershell
dotnet build Source/SimpleAccess.sln
dotnet build Source/SimpleAccess.SqlServer/SimpleAccess.SqlServer.csproj -f net6.0   # one project, one TFM

dotnet test Source/SimpleAccess.SqlServer.Test -f net6.0
dotnet test Source/SimpleAccess.SQLite.Test
dotnet test Source/SimpleAccess.SqlServer.Test -f net6.0 --filter "FullyQualifiedName~SqlEntityRepositoryTest"
dotnet test Source/SimpleAccess.SqlServer.Test -f net6.0 --filter "FullyQualifiedName~SqlEntityRepositoryTest.InsertWithSequenceTest"
```

- Library projects multi-target `net452;netstandard2.0;netstandard2.1;net6.0` (SQLite projects stop at `netstandard2.1`). The SQL Server test project targets `net452;netcoreapp3.1;net6.0`, so pass `-f` to avoid running the suite three times; the SQLite test project is `netcoreapp3.1` only.
- Library projects have `GeneratePackageOnBuild=true` — every build emits `.nupkg`/`.snupkg` into `bin/`. Package version is the `<Version>`/`<AssemblyVersion>` in each csproj; bump those (and `PackageReleaseNotes`) when releasing. The `.nuspec` files and the commented-out old-style project XML at the bottom of several csproj files are legacy leftovers.
- There is no linter or CI configuration.

### Test prerequisites

Tests are xUnit integration tests against real databases, with test parallelization disabled assembly-wide (`GlobalDeclearations.cs`).

- **SQL Server tests** need a `SimpleAccessTest` database created from `Source/SimpleAccess.SqlServer.Test/DbScript.sql` (tables, sequences, a view, and the `{Table}_{Action}` stored procedures used by `SqlSpRepository`). Most test classes **hard-code a connection string in their constructor** (`.\SQLEXPRESS2017`, `sa`/`Test123`); only the fixtures in `DbConfiguration.cs` use the `sqlDefaultConnection` name. To run against a different instance, the constructor strings must be edited — changing `appsettings.json`/`App.config` alone is not enough. Each test's constructor re-seeds data by running `DbConfiguration.DbInitialScript`.
- **SQLite tests** need no setup: they create `TempDb.db` in the working directory and build the schema from `DbConfiguration.DbInitialScript`.

## Architecture

### Project layering

```
SimpleAccess.Common        attributes only ([Entity], [PrimaryKey], [Identity], [DbColumn], [NotMapped], [IgnoreInsert/Update/Select], ...) — namespace `SimpleAccess`
  └─ SimpleAccess.Core     ISimpleAccess / ISimpleAccessAsync, EntityInfo, ISqlBuilder, DynamicQuery (expression → SQL), DataReader→object mapping, settings, logger
       ├─ SimpleAccess.Repository          provider-agnostic ISimpleAccessRepository(+Async), PagedData, PagedListParameters
       ├─ SimpleAccess.SqlServer           SqlSimpleAccess (partial: sync + Async file), SqlTransactionAsyncContext
       │    └─ SimpleAccess.SqlServer.Repository   SqlEntityRepository, SqlSpRepository, SQL builders, extension methods
       └─ SimpleAccess.SQLite (folder `SimpleAccess.Sqlite`)
            └─ SimpleAccess.SQLite.Repository      SQLiteEntityRepository (no stored-procedure variant)
```

`SimpleAccess.MySql` and `SimpleAccess.Oracle` exist on disk but are **not in the solution** and still have the older shape (repository inside the provider project, no net6.0). `Source/SimpleAccess.Core/Attributes/*.cs` are stale copies excluded via `<Compile Remove>` — the live attributes are in `SimpleAccess.Common`.

### Core abstractions

- `ISimpleAccess<TDbConnection, TDbTransaction, TDbCommand, TDataParameter, TDbDataReader, TDbTransactionAsyncContext>` (Core) is the generic contract; each provider closes it over its ADO.NET types (`ISqlSimpleAccess`, `ISQLiteSimpleAccess`). Almost every method comes in a matrix of overloads: with/without explicit `CommandType`, with/without a transaction, and parameters as either `params TDataParameter[]` or an anonymous `object`. Adding or changing a method means touching the Core interface, the async interface, and each provider's sync and async partial files.
- `ISimpleAccessRepository<...>` (Repository project) is the same idea for repositories; `ISqlRepository` / `ISQLiteRepository` close it.
- `EntityInfo<TISqlBuilder, TDbParameter>` reflects over an entity type once (table/view name from `[Entity]`, key and column attributes) and owns an `ISqlBuilder<TDbParameter>` that produces statements and parameters. EntityInfos are cached in static dictionaries on the `*RepositorySetting` classes (`SqlEntityRepositorySetting`, `SqlSpRepositorySetting`, `SQLiteEntityRepositorySetting`).
- Two SQL Server repository strategies share `ISqlRepository` and differ only in the builder:
  - `SqlEntityRepository` + `SqlEntitiesSqlBuilder` — generates inline SQL (`CommandType.Text`).
  - `SqlSpRepository` + `SqlSpSqlBuilder` — calls stored procedures named by the patterns in `SqlSpRepositorySetting` (default `{0}_GetAll`, `{0}_GetById`, `{0}_Find`, `{0}_Insert`, `{0}_Update`, `{0}_Delete`, `{0}_GetPagedList`, ...). `SqlRepository` is just a subclass of `SqlSpRepository` kept for backward compatibility.
- `DynamicQuery` (`SimpleAccess.Core/Entity/DynamicQuery.cs`, namespace `SimpleAccess.Core.Entity.RepoWrapper`) walks `Expression<Func<TEntity, bool>>` trees and turns them into WHERE/HAVING clauses plus parameters. It backs `Find`, `FindAll`, `DeleteAll(expression)`, paging, `IsExist`, and aggregates. Value formatting here must stay culture-invariant (see recent decimal-separator fix).
- Paging (`GetEntitiesPagedList`/`GetDynamicPagedList`), `IsExist`, and aggregates (`Count/Sum/Min/Max/Avg`, group-by aggregates) are implemented as **extension methods** on the repository interface in `SqlRepositoryExtensions*.cs` / `SQLiteRepositoryExtensions*.cs` (partial static classes with one overload per numeric type), not as interface members.

### Cross-cutting conventions

- **SQLite mirrors SQL Server file-for-file.** `SimpleAccess.SQLite*` are near copies of the `SimpleAccess.SqlServer*` projects with type names swapped. A fix or feature in one provider's SimpleAccess/repository/builder/extensions usually needs the same change in the other.
- **Conditional compilation by TFM.** Each csproj defines its own symbols per target (`NET452;NETFULL`, `NETSTANDARD2_0`, `NETSTANDARD2_1`, `NET6_0_OR_GREATER`). The main use is the SQL client switch: `net452` and `netstandard2.0` use `System.Data.SqlClient`; `netstandard2.1` and `net6.0` use `Microsoft.Data.SqlClient`. Any new file in the SQL Server projects (or tests) that touches `Sql*` ADO.NET types needs the same `#if` block around its `using`.
- **Connection strings are passed straight to the provider connection.** Despite doc comments saying "connection string name or full connection string", the `string` constructors of `SqlSimpleAccess` do `new SqlConnection(connection)`; only the `net452` static constructor reads `DefaultConnection` from `ConfigurationManager`. Elsewhere set the static `SqlSimpleAccess.DefaultConnectionString` or pass a full string.
- Entities are plain classes with a parameterless constructor (`where TEntity : new()`); keys are declared with `[Identity]` (DB identity) or `[PrimaryKey]` (optionally with a sequence name, e.g. `[PrimaryKey("[dbo].[Seq_Employees]")]`, or a unique-identifier generation mode).
- `docs/` is generated API reference markdown (Sandcastle-style, one file per member) — don't hand-edit it.
