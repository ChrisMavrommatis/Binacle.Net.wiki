The Diagnostics Module provides essential diagnostic features such as logging, health checks, and telemetry. It is always active and cannot be deactivated. However, only the **Logging** feature is enabled by default, while all the other features require explicit opt-in to be activated.

## ⚙️ Configuration
All configuration files for the Diagnostics Module are located in `/app/Config_Files/DiagnosticsModule`. Below is the file structure:

```text
app
└── Config_Files
    └── DiagnosticsModule
        ├── HealthChecks.json
        ├── OpenTelemetry.json
        ├── PackingLogs.json
        └── Serilog.json
```

## 🛠️ Logging
Binacle.Net utilizes Serilog for logging. For detailed instructions on configuring and customizing logging, visit the [Logging](Configuration%3A-Diagnostics-Module-%E2%80%90-Logging) page.

## 🩺 Health Checks
Enable and configure Health Checks to monitor the status of Binacle.Net. For more information, refer to the [Health Checks](Configuration%3A-Diagnostics-Module-%E2%80%90-Health-Checks) page.

## 📦 Packing Logs
Packing Logs track API usage by logging requests and their corresponding results for later analysis. For detailed information on configuring and using packing logs, see the [Packing Logs](Configuration%3A-Diagnostics-Module-%E2%80%90-Packing-Logs) page.

## 📊 OpenTelemetry
OpenTelemetry enables distributed tracing, metrics collection, and logging to provide comprehensive insights into your application's performance. To integrate and configure OpenTelemetry for these features, visit the [OpenTelemetrυ](Configuration%3A-Diagnostics-Module-%E2%80%90-OpenTelemetry) page.