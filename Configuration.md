Binacle.Net is designed for flexibility, with many optional features that can be activated as needed. Most features reside within modules, which may have compatibility limitations depending on your stack, technologies, or databases.

## 📖 Table of Contents
- [📂 Configuration Files](#-configuration-files)
  - [📑 Directory Structure](#-directory-structure)
- [⚙️ Overriding Configuration](#%EF%B8%8F-overriding-configuration)
  - [📝 Using Production Overrides](#-using-production-overrides-filenameproductionjson)
  - [🌍 Using Environment Variables](#-using-environment-variables)
- [🔧 Configuration Sections](#-binaclenet-modules-overview)
  - [1️⃣ Core](#1%EF%B8%8F⃣-binaclenet-core)
  - [2️⃣ Diagnostics Module](#2%EF%B8%8F%E2%83%A3-diagnostics-module)
  - [3️⃣ Service Module](#3%EF%B8%8F%E2%83%A3-service-module)
  - [4️⃣ UI Module](#4%EF%B8%8F%E2%83%A3-ui-module)

---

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
- **Direct file edits** (or bind mounts) – _not recommended for production_.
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

## 🔧 Binacle.Net Modules Overview
This overview guides you through the key areas of the system, with quick links to detailed sections on configuration and setup.

### 1️⃣ Binacle.Net Core
The foundation of Binacle.Net, including the base API functionality, Swagger UI, and presets.
- [Core Overview](Configuration%3A-Core)
- [Presets](Configuration%3A-Core-‐-Presets)


### 2️⃣ Diagnostics Module
Manages system health, logging, and telemetry. This module is always enabled, but not all of its features come enabled by default.
- [Diagnostics Module Overview](Configuration%3A-Diagnostics-Module)
- [Logging](Configuration%3A-Diagnostics-Module-‐-Logging)
- [Health Checks](Configuration%3A-Diagnostics-Module-‐-Health-Checks)
- [Packing Logs](Configuration%3A-Diagnostics-Module-‐-Packing-Logs)
- [OpenTelemetry](Configuration%3A-Diagnostics-Module-‐-OpenTelemetry)

### 3️⃣ Service Module
Makes Binacle.Net run as a managed service, adding authentication and rate limiting.
- [Service Module Overview](Configuration%3A-Service-Module)
- [Database](Configuration%3A-Service-Module-‐-Database)
- [Authentication](Configuration%3A-Service-Module-‐-Authentication)
- [Users](Configuration%3A-Service-Module-‐-Users)
- [Rate Limiter](Configuration%3A-Service-Module-‐-Rate-Limiter)

### 4️⃣ UI Module
Adds a UI for a packing demo and protocol decoder.
- [UI Module Overview](Configuration%3A-UI-Module)