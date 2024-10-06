The **Diagnostics Module** provides essential diagnostic features such as logging, health checks, and telemetry. This module is always active and cannot be deactivated; however, only the logging feature is enabled by default. The other features—health checks and telemetry—require explicit opt-in to be activated.


## Features
- **Logging**: Enabled by default, this feature provides crucial insights into system operations.
- **Health Checks**: Allows you to monitor the overall health of your services and components.
- **Telemetry**: Enables detailed tracking and metrics for performance monitoring.

## Configuration
All configuration files for the **Diagnostics Module** are located in `/app/Config_Files/DiagnosticsModule`. Below is the structure:
```text
app
└── Config_Files
    └── DiagnosticsModule
        ├── ConnectionStrings.json
        ├── HeathChecks.json
        └── Serilog.json
```