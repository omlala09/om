# Enterprise HRMS

A Human Resource Management System built with ASP.NET Core Web API on the backend and Angular on the frontend. This repo tracks employees, departments, attendance, leave, projects, and payroll, and includes a dashboard with basic reporting and analytics.

This is a work in progress. The backend has EF Core models, a DbContext, and controllers for the dashboard, reports, and profile — the three things the Angular app actually calls — plus a dev-only seeder so you get real data on first run. The frontend's dashboard charts, employee reports (Excel/PDF), and profile page all hit real endpoints now. Employee/Department/Attendance/Leave/Project CRUD, JWT auth, and password changes are still open — see the roadmap below.

## Tech stack

| Layer          | Tech                              |
|----------------|------------------------------------|
| Backend        | ASP.NET Core 8 Web API             |
| ORM            | Entity Framework Core              |
| Frontend       | Angular                            |
| Charts         | Chart.js                           |
| Database       | SQL Server                         |
| Containers     | Docker / Docker Compose            |
| CI             | GitHub Actions                     |

## Project structure

```
EnterpriseHRMS/
├── EnterpriseHRMS.sln
├── EnterpriseHRMS.API/        ASP.NET Core Web API
│   ├── Models/                 Employee, Department, Attendance, Leave, Project, ProjectEmployee
│   ├── DTOs/                   Request/response shapes for the dashboard, reports, and profile
│   ├── Controllers/            DashboardController, ReportController, ProfileController
│   ├── Services/                ExcelReportService, PdfReportService
│   ├── Data/                    AppDbContext, DbSeeder (dev-only sample data)
│   ├── Program.cs
│   ├── appsettings.json
│   └── EnterpriseHRMS.API.csproj
├── EnterpriseHRMS.UI/          Angular frontend
│   ├── src/app/
│   │   ├── dashboard/           Dashboard, reports, notifications
│   │   ├── profile/             Profile, settings, change password, admin panel
│   │   ├── shared/               Loading spinner, shared UI
│   │   ├── errors/               401 / 403 / 404 / 500 pages
│   │   ├── core/                 HTTP interceptors
│   │   ├── app.component.*
│   │   ├── app.config.ts
│   │   └── app.routes.ts
│   ├── src/environments/
│   ├── angular.json
│   └── package.json
├── Docker/                     Dockerfiles + nginx config
├── docker-compose.yml
└── .github/workflows/ci.yml    Build/test pipeline
```

## Data model

- **Employee** — belongs to a Department, has many Attendance and Leave records, and can be assigned to multiple Projects via `ProjectEmployee`.
- **Department** — has many Employees.
- **Attendance** — daily check-in/check-out record per Employee.
- **Leave** — leave requests with a status field (pending/approved/rejected).
- **Project** / **ProjectEmployee** — many-to-many mapping between Employees and Projects.

## API endpoints

| Method | Route                          | Status |
|--------|---------------------------------|--------|
| GET    | `/api/Dashboard`                | Live — aggregate counts from the DB |
| GET    | `/api/Dashboard/employees`      | Live — active/inactive counts |
| GET    | `/api/Dashboard/attendance`     | Live — today's present/absent |
| GET    | `/api/Dashboard/payroll`        | Live — current active-employee salary total |
| GET    | `/api/Report/employees/excel`   | Live — generates a real .xlsx via ClosedXML |
| GET    | `/api/Report/employees/pdf`     | Live — generates a real .pdf via iText7 |
| GET    | `/api/Profile`                  | Live, but "current user" is a placeholder (first employee) until auth exists |
| PUT    | `/api/Profile`                  | Live, same placeholder caveat |
| POST   | `/api/Profile/upload-image`     | Live — saves to `wwwroot/uploads` and serves it back |
| POST   | `/api/Profile/change-password`  | Returns `501` — there's no auth/password store to change yet |

## Database migrations

No migrations are checked in yet. After cloning, generate the initial one:

```bash
cd EnterpriseHRMS.API
dotnet ef migrations add InitialCreate
dotnet ef database update
```

On startup in the Development environment, the API also applies any pending migrations automatically and seeds a handful of sample employees/departments/attendance/leave records if the database is empty.

## Running locally

### Backend

```bash
cd EnterpriseHRMS.API
dotnet restore
dotnet ef database update
dotnet run
```

### Frontend

```bash
cd EnterpriseHRMS.UI
npm install
ng serve
```

### With Docker Compose

```bash
docker compose up --build
```

This spins up the API, the Angular app (served through nginx), and a SQL Server container.

## Roadmap

- [x] EF Core models and DbContext
- [x] Runnable Web API host (Swagger, CORS, health check, static file serving)
- [x] Angular app shell, routing, and all frontend modules
- [x] Dashboard, Report, and Profile controllers + DTOs
- [x] Dev-only seed data
- [ ] Employee/Department/Attendance/Leave/Project CRUD controllers
- [ ] Repository pattern + service layer for the remaining modules
- [ ] JWT authentication + ASP.NET Identity
- [ ] Real change-password flow (currently returns 501 — no auth to check against)
- [ ] Fluent Validation
- [ ] Deployment guide (IIS / Azure App Service)

## License

MIT
