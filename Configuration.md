Binacle.Net is designed for flexibility, with many optional features that can be activated as needed. Most features reside within modules, which may have compatibility limitations depending on your stack, technologies, or databases.

## 📂 Configuration Files
Configuration files are located in `Config_Files` (or `/app/Config_Files` in a containerized environment).

### 📑 Directory Structure
```text
app
└── Config_Files
    ├── Features.json
    ├── Presets.json
    ├── DiagnosticsModule
    │   ├── HealthChecks.json
    │   ├── OpenTelemetry.json
    │   ├── PackingLogs.json
    │   ├── Serilog.json
    ├── ServiceModule
    │   ├── ConnectionStrings.json
    │   ├── JwtAuth.json
    │   ├── RateLimiter.json
    │   └── Users.json
    └── UiModule
        └── ConnectionStrings.json
```

## ⚙️ Overriding Configuration
Configuration can be changed using:
- **Direct file edits** (or bind mounts) – not recommended for production.
- **Production overrides** (`<filename>.Production.json`) – Override specific settings without modifying the original file.
- **Environment variables** – Take precedence over configuration files.

### 📝 Using Production Overrides (`<filename>.Production.json`)
Instead of modifying the following example file `Settings.json`:

```json
{
  "Settings": {
    "Enabled": false,
    "DataFolderPath": "/data",
    "Logs": {
      "FileFormat": "dd-MM-yyyy.txt",
      "Retention": 4
    }
  }
}
```

Create `Settings.Production.json` with only the necessary changes and place it at the same directory as `Settings.json`:

```json
{
  "Settings": {
    "Enabled": true,
    "Logs": {
      "Retention": 5
    }
  }
}
```

### 🌍 Using Environment Variables
You can override any setting using environment variables, replacing nested properties with double underscores (`__`):

```bash
Settings__Enabled=True
Settings__Logs__Retention=5
```
