The Diagnostics Module provides essential diagnostic features such as logging, health checks, and telemetry. It is always active and cannot be deactivated. However, only the Logging feature is enabled by default, while Health Checks and Telemetry require explicit opt-in to be activated.

## ⚙️ Configuration
All configuration files for the Diagnostics Module are located in /app/Config_Files/DiagnosticsModule. Below is the file structure:

```text
app
└── Config_Files
    └── DiagnosticsModule
        ├── HealthChecks.json
        ├── OpenTelemetry.json
        ├── PackingLogs.json
        └── Serilog.json
```

## Logging

## Health Checks

## Packing