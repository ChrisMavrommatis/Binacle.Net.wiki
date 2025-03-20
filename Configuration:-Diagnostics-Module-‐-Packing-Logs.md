### 🛠️ Configuration
Packing Logs are configured via the `PackingLogs.json` file. 

Below is the default configuration:

```json
{
  "PackingLogs": {
    "Enabled": false,
    "LegacyPacking": {
      "Path": "data/pack-logs/legacy-packing/",
      "FileName": "{0}.ndjson",
      "DateFormat": "yyyyMMdd",
      "ChannelLimit": 100
    },
    "LegacyFitting": {
      "Path": "data/pack-logs/legacy-fitting/",
      "FileName": "{0}.ndjson",
      "DateFormat": "yyyyMMdd",
      "ChannelLimit": 100
    },
    "Packing": {
      "Path": "data/pack-logs/packing/",
      "FileName": "{0}.ndjson",
      "DateFormat": "yyyyMMdd",
      "ChannelLimit": 100
    }
  }
}
```

You can modify the Health Checks using **Production Overrides** by creating a `PackingLogs.Production.json` file, or by using **Environment Variables**.
- Location: `/app/Config_Files/DiagnosticsModule` 
- Full Path: `/app/Config_Files/DiagnosticsModule/PackingLogs.Production.json`

For more information on this refer to the [Configuration](Configuration#%EF%B8%8F-overriding-configuration) page.


