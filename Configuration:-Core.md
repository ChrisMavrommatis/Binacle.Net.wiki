At the heart of Binacle.Net, the Core module provides essential API functionality, as described in the [About the API](About-the-API) page. It also supports customizable presets and includes the Swagger UI (which is disabled by default).

## ⚙️ Configuration
All configuration files for **Binacle.Net Core** are located in `/app/Config_Files`. Below is the structure:
```text
app
└── Config_Files
    ├── Features.json
    └── Presets.json
```

## 🎛️ Presets
For detailed instructions on how to customize presets, visit the [Presets](Configuration%3A-Core-‐-Presets) page.

## 🔧 Features Configuration
The `Features.json` file in Binacle.Net allows you to enable or disable various system features. This flexibility enables you to configure the modules and components that are part of Binacle.Net.

You can customize features in one of the following ways:

- **Using Production Overrides**<br>
Create a `Features.Production.json` file to override default settings with your desired configuration.

- **Using Environment Variables**<br>
Set environment variables directly for specific features. For example, set `SWAGGER_UI=True` to enable Swagger UI, without needing to specify the full configuration path.

## 🔑 Swagger UI
By default, the Swagger UI is disabled. To enable it, use one of the following methods:

1. **Using Environment Variables**<br>
Set the environment variable `SWAGGER_UI=True`.

2. **Using Production Overrides**<br>
Alternatively, create or update the `Features.Production.json` file with the following content:
```json
{
  "Features": {
    "SWAGGER_UI": "True"
  }
}
```
This will activate the Swagger UI, providing an interactive interface for exploring the API.

## 🔌 Changing the Internal Port
By default, Binacle.Net runs on port `8080`. If you need to specify a different internal port within a container, use the `ASPNETCORE_HTTP_PORTS` environment variable.

For example, to run the application on port `80` inside the container, use the following command:

```bash
docker run --name binacle-net -e ASPNETCORE_HTTP_PORTS=80 -e SWAGGER_UI=True -p 8080:80 binacle/binacle-net:latest
```