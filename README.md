# Student Management System (WinForms / .NET 8 / SQL Server / ADO.NET) - CS312

Windows Forms desktop application. All data access is done with **ADO.NET** (`Microsoft.Data.SqlClient`):
`SqlConnection`, `SqlCommand`, `SqlParameter`, `SqlDataReader`, `SqlDataAdapter`, `DataTable`, `DataSet`,
`BindingSource` and explicit `SqlTransaction`s. No ORM is used.

## Requirements
- Visual Studio 2022 (17.8+) with the **.NET desktop development** workload, or the .NET 8 SDK
- SQL Server LocalDB (installed with Visual Studio), SQL Server Express or any SQL Server instance
- Internet access for the first NuGet restore

## Run it
1. Open `StudentManagementSystem.sln`, set **StudentManagementSystem.WinForms** as the startup project, press **F5**
   (or run `Run.bat`).
2. On the first run the application creates the database automatically by executing the scripts in `Database/`
   (only when the database / tables are missing, so your data is kept on the next runs).

### Or create the database manually (SSMS / Azure Data Studio)
Run these files in order:
1. `Database/01_CreateDatabase.sql`   - creates `StudentManagementSystemDb`
2. `Database/02_CreateTables.sql`     - tables, primary/foreign keys, constraints, indexes
3. `Database/03_SeedData.sql`         - roles, faculty, departments, admin account and sample data

### Connection string
`src/StudentManagementSystem.WinForms/appsettings.json` -> `ConnectionStrings:DefaultConnection`
(default: LocalDB with Windows authentication, so **no password is stored in the repository**).
For SQL Server Express use `Server=.\\SQLEXPRESS;Database=StudentManagementSystemDb;Trusted_Connection=True;TrustServerCertificate=True`.

### Accounts created by the seed script
| Role | Login | Password |
|---|---|---|
| Admin | `admin` | `Admin@12345` |
| Student | Student ID `202600001` ... `202600008` | `Student@123` |

New students can register themselves (the Student ID is generated automatically).

## Settings (`appsettings.json`)
| Key | Meaning |
|---|---|
| `ConnectionStrings:DefaultConnection` | SQL Server connection string |
| `Academic:MinimumRegistrationAge` | Minimum age for registration |
| `Academic:CurrentSemester` | `First` / `Second` - enrollment is only allowed for courses of this semester |

## Solution structure
- `Core` - DTOs, enums, constants, interfaces (services, repositories, unit of work)
- `Infrastructure` - ADO.NET: `SqlDb` (connection / command / transaction helper), repositories with parameterized SQL, database initializer
- `Services` - business rules, validation, authentication (BCrypt), reports, PDF / Excel export
- `WinForms` - forms, reusable controls, dependency injection (composition root)
- `Database` - SQL scripts
- `docs` - `CS312_Requirements_Map.md` (where each course requirement is implemented) and `TESTING.md` (manual test checklist)

Logs are written to `logs/` next to the executable (no passwords or national IDs are logged).
PDF export uses QuestPDF (Community license).
