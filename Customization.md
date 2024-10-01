Binacle.Net is customizable, with many optional features that can be activated as needed. Most of these features are specialized and reside within modules, meaning they may have compatibility limitations depending on your stack, technologies, or databases.

All configuration files are located in the `Config_Files` folder. In the container, this path is `/app/Config_Files`.

Binacle.Net is modular, with each module offering additional functionality and various customization options.

## Core
At its core, Binacle.Net provides the API as described in [About the API](About-the-API). It allows for customization of presets to suit your specific needs. The Swagger UI is also included but is disabled by default.

- **Presets**:
For more details on how to customize presets, see [Customizing Presets](Customizing-Presets).

- **Swagger UI**:
To enable the Swagger UI, you can either set the environment variable `SWAGGER_UI=True` or update the feature flag in the configuration `Features.json` file:
```json
﻿{
  "Features": {
    "SERVICE_MODULE": "NotSet",
    "SWAGGER_UI": "True",
    "UI_MODULE": "NotSet"
  }
}
```

## Diagnostics Module
This module offers logging, health checks, and telemetry. While the **Diagnostics Module** is always active and cannot be disabled, individual features like health checks and telemetry must be manually enabled, with logging being the default feature.

For more details on the configuration of the Diagnostics Module, refer to [Configuring the Diagnostics Module](Configuring-the-Diagnostics-Module).

## Service Module
The **Service Module** adapts Binacle.Net for public use by adding rate limiting to calculation endpoints and user authentication, allowing authenticated users to bypass rate limits. This module requires a database to function.

For setup instructions, refer to [Setting up the Service Module](Setting-up-the-Service-Module).

## UI Module
The **UI Module** adds a user interface, including a visualizer demo for the Packing function, allowing users to see the packing process in action.

For detailed setup instructions, see [Setting up the UI Module](Setting-up-the-UI-Module).


By customizing the various modules within Binacle.Net, you can tailor the API to meet your specific needs, whether you're looking for enhanced diagnostics, public environment support, or a user-friendly interface for packing visualization. Each module offers flexibility, enabling you to activate only the features that align with your requirements. As you integrate these modules, refer to the linked configuration guides to ensure a seamless setup process, maximizing the functionality and efficiency of Binacle.Net in your environment.