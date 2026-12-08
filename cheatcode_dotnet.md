# .NET (.NET 11 & .NET 10 LTS) + Entity Framework Core Cheat Sheet

> **Latest versions (as of Dec 2026):**
> - **.NET 11** — Latest Standard Term Support (**STS**, released Nov 2026)
> - **.NET 10** — Latest Long Term Support (**LTS**, released Nov 2025, 3-year support)

Follow these steps in order from creating a project (or single-file app) to running EF Core migrations and publishing.

---

## Step 1: Check SDK & Create a Project (or File-Based App)

### Option A — Standard Project & Solution

```powershell
dotnet --info                                  # Check installed .NET SDKs, runtimes, and OS details
dotnet --version                               # Check the active .NET SDK version
dotnet new list                                # List all available project templates
dotnet new sln -n MySolution                   # 1. Create a solution (.sln / .slnx)
dotnet new webapi -n MyApi                     # 2a. Create an ASP.NET Core Web API project
dotnet new mvc -n MyWebApp                     # 2b. Or create an ASP.NET Core MVC project
dotnet new console -n MyConsole                # 2c. Or create a Console application
dotnet sln add MyApi/MyApi.csproj              # 3. Add project to the solution
dotnet reference add --project MyApi/MyApi.csproj ../MyCore/MyCore.csproj  # Optional: link class library
```

### Option B — File-Based App (No `.csproj` Needed, .NET 10 / .NET 11+)

Run single C# files directly with `#:` directives (`#:package`, `#:sdk`, `#:property`, `#:include`):

```powershell
dotnet run app.cs                              # Run a standalone .cs file directly
dotnet package add Humanizer --file app.cs     # Add a NuGet package to a file-based app (.NET 11+)
dotnet reference add --file app.cs ../Lib/Lib.csproj  # Reference a project from a file-based app
dotnet project convert app.cs                  # Convert file-based app into a full .csproj project
```

---

## Step 2: Install NuGet Packages & EF Core CLI Tool

Install Entity Framework Core packages inside your project folder (use `--version 11.*` for .NET 11 or `--version 10.*` for .NET 10 LTS; omit `--version` to install the latest stable version):

```powershell
dotnet package add Microsoft.EntityFrameworkCore.SqlServer   # SQL Server provider (EF Core 11/10)
dotnet package add Microsoft.EntityFrameworkCore.Tools       # Enables Package Manager Console (PMC) commands
dotnet package add Microsoft.EntityFrameworkCore.Design      # Required for `dotnet ef` CLI commands on projects
dotnet package list                                          # View installed NuGet packages
dotnet package update                                        # Check/update outdated NuGet packages
```

> **Note:** `dotnet add package` still works as an alias; `dotnet package add/list/update/remove` is the newer consistent syntax.

Install or update the **EF Core CLI tool** globally once per machine:

```powershell
dotnet tool install --global dotnet-ef         # Install latest `dotnet-ef` globally
dotnet tool update --global dotnet-ef          # Update `dotnet-ef` to match .NET 11 / 10
```

---

## Step 3: Configure Local Secrets (Connection Strings & Keys)

Keep database passwords and API keys out of `appsettings.json` and Git:

```powershell
dotnet user-secrets init                       # Enable user secrets in .csproj
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=.;Database=MyDb;Trusted_Connection=True;TrustServerCertificate=True;"
dotnet user-secrets list                       # View stored local secrets
dotnet user-secrets remove "ConnectionStrings:DefaultConnection"  # Remove a secret
```

---

## Step 4: Restore, Format, Build, Run & Test

```powershell
dotnet restore                                 # 1. Restore NuGet packages
dotnet format                                  # 2. Format code according to .editorconfig rules
dotnet build                                   # 3. Compile the project or solution
dotnet run                                     # 4a. Run the application
dotnet watch                                   # 4b. Run with hot reload on file changes
dotnet test                                    # 5. Run unit/integration tests
dotnet clean                                   # Clean bin/ and obj/ build folders
```

---

## Step 5: Entity Framework Core Migrations (Create & Update Database)

### Option A — Package Manager Console (Visual Studio)

Run in order after creating or updating your `DbContext` and entity models:

```powershell
Add-Migration "InitialCreate"                  # 1. Create migration files (use a unique name each time)
Update-Database                                # 2. Apply pending migrations to SQL Server
```

> **Note:** In EF Core 11+, `UseSqlServer` defaults to SQL Server compatibility level 160 (SQL Server 2022). Configure compatibility level explicitly if targeting SQL Server 2019 or older.

Additional PMC commands when needed:

```powershell
Get-Migration                                  # List all migrations and applied status
Remove-Migration                               # Undo the last migration (before Update-Database)
Update-Database "MigrationName"                # Migrate or roll back to a specific migration
Update-Database 0                              # Revert all applied migrations in the database
Script-Migration                               # Generate raw SQL script for all migrations
Script-Migration "FromMigration" "ToMigration" # Generate SQL script between two migrations
Bundle-Migration                               # Create standalone migration executable (efbundle.exe)
Get-DbContext                                  # Inspect registered DbContext details
Scaffold-DbContext "Server=.;Database=MyDb;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models  # Database-first: generate models from existing DB
Drop-Database                                  # Delete the database (use with caution)
```

### Option B — .NET CLI (`dotnet ef`) (Terminal / VS Code)

Run in order from the project folder containing `.csproj`:

```powershell
dotnet ef migrations add InitialCreate         # 1. Create a new migration
dotnet ef database update                      # 2. Apply pending migrations to database
```

Additional `dotnet ef` CLI commands:

```powershell
dotnet ef migrations list                      # List all migrations and status
dotnet ef migrations remove                    # Remove the last unapplied migration
dotnet ef migrations script                    # Generate SQL script from migrations
dotnet ef migrations bundle                    # Build a standalone migration executable
dotnet ef database update InitialCreate        # Migrate or roll back to a specific migration
dotnet ef database update 0                    # Revert all migrations in the database
dotnet ef dbcontext info                       # Show DbContext configuration details
dotnet ef dbcontext scaffold "Server=.;Database=MyDb;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer -o Models  # Generate models from existing DB
dotnet ef database drop                        # Delete the database (use with caution)
```

---

## Step 6: Publish for Deployment

```powershell
dotnet publish -c Release -o ./publish         # Framework-dependent Release publish
dotnet publish -c Release --self-contained -r win-x64 -o ./publish  # Self-contained Windows x64 build
```
