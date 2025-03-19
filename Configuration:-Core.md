At the heart of Binacle.Net, the Core module provides essential API functionality, as detailed in [About the API](About-the-API). It also includes customizable presets and the Swagger UI (disabled by default).

## ⚙️ Presets
For information on how to customize presets, refer to the [Presets](Configuration%3A-Core-‐-Presets) page.

## 🔧 Features
The `Features.json` file in Binacle.Net allows you to enable or disable various features of the system. It provides flexibility in configuring the modules and components that are part of Binacle.Net.

You can customize features in one of the following ways:
- **Using Production Overrides**: Create a `Features.Production.json` file with the desired configuration to override default settings.
- **Using Environment Variables**: For features, you can set environment variables directly, specifying just the feature name (e.g., `SWAGGER_UI=True`) without needing the full configuration path.


## 🔑 Swagger UI
By default, the Swagger UI is disabled. To enable it, you can choose one of the following methods:

1. Using Environment Variables
Set the environment variable `SWAGGER_UI=True`.

2. Using Production Override
Alternatively, create or update the `Features.Production.json` file with the following configuration:

```json
{
  "Features": {
    "SWAGGER_UI": "True"
  }
}
```
This will activate the Swagger UI interface, providing an interactive way to explore the API.