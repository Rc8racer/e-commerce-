# WorkLog API

## Developer Commands

Run commands from the repo root (`C:\Users\DINESH DHANANJAY\worklog`) unless noted.

### Setup
```powershell
dotnet --version
dotnet restore .\WorkLog.API\WorkLog.API.csproj
```

### Build
```powershell
dotnet build .\WorkLog.API\WorkLog.API.csproj
```

### Run API
```powershell
dotnet run --project .\WorkLog.API\WorkLog.API.csproj
```

Swagger (development):
- `https://localhost:xxxx/swagger`
- `http://localhost:xxxx/swagger`

### EF Core Migrations
Create migration:
```powershell
dotnet ef migrations add <MigrationName> --project .\WorkLog.API\WorkLog.API.csproj
```

Apply migration to database:
```powershell
dotnet ef database update --project .\WorkLog.API\WorkLog.API.csproj
```

List migrations:
```powershell
dotnet ef migrations list --project .\WorkLog.API\WorkLog.API.csproj
```

Remove last migration (only if not applied to DB):
```powershell
dotnet ef migrations remove --project .\WorkLog.API\WorkLog.API.csproj
```

### Common Issues
`Build failed` with file lock on `WorkLog.API.exe`:
```powershell
Get-Process WorkLog.API | Stop-Process -Force
```
Then run build/migration again.

`dotnet ef` not found:
```powershell
dotnet tool install --global dotnet-ef
```

### API Test Endpoints
- `GET /api/Employees`
- `POST /api/Employees`
