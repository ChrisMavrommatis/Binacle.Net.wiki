Health checks are essential for maintaining the reliability and availability of your application. In Binacle.Net, they provide a structured way to monitor system health and integrate with external monitoring tools. By enabling health checks, you can:

- ✅ Detect failures early and prevent service disruptions.
- 🚦 Integrate with load balancers to ensure traffic is routed to healthy instances.
- 📊 Monitor system health in real-time with external tools like Prometheus and Grafana.

## 🛠️ Configuration
Health checks are configured via the `HealthChecks.json` file. 

Below is the default configuration:

```json
{
  "HealthChecks": {
    "Enabled": false,
    "Path": "/_health",
    "RestrictedIPs": [],
    "RestrictedChecks": []
  }
}
```

You can modify the Health Checks using **Production Overrides** by creating a `HealthChecks.Production.json` file, or by using **Environment Variables**.
- 📁 Location: `/app/Config_Files/DiagnosticsModule` 
- 📌 Full Path: `/app/Config_Files/DiagnosticsModule/HealthChecks.Production.json`

For more information on this refer to the [Configuration](Configuration#%EF%B8%8F-overriding-configuration) page.

## 🔧 Configuration Options
- **Enabled** (_boolean_) – Enables (true) or disables (false) health checks.
- **Path** (_string_) – The endpoint path that health checks respond to (default: `/_health`).
- **RestrictedIPs** (_array_) – Defines which IPs can perform health checks.
- **RestrictedChecks** (_array_) – Excludes specific health checks from execution.

## 🔒 Restricting Access
By default, health checks are publicly accessible. However, you can restrict access by defining specific IPs or subnets in RestrictedIPs:

```json
"RestrictedIPs": [
  "192.168.1.1",                // Single IP
  "192.168.1.0-192.168.1.255",  // IP Range
  "192.168.1.0/24",             // CIDR notation 
  "10.0.0.0/8"                  // Larger subnet range
]
```
This ensures that only authorized systems can query the health check endpoint.

## 🛠️ Built-in Checks
Binacle.Net comes with built-in health checks, including:

- ✅ **Database Check** – (Available with the **Service Module**) Queries the database to verify its health.

You can disable specific checks using the RestrictedChecks option. Example:

```json
"RestrictedChecks": [
  "Database"
]
```
This can be useful if you cannot restrict access via RestrictedIPs but still want to hide sensitive system details from unauthorized users.

