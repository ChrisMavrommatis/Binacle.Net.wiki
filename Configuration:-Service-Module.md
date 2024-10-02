## Contents
The **Service Module** was designed to make Binacle.Net suitable for public environments. It adds crucial features such as rate limiting on calculation endpoints, user management, and authentication, allowing authenticated users to bypass the rate limiter.

Ideally, Binacle.Net should be hosted in a private cloud or environment, as the module was primarily created for its internal needs. Key decisions, such as database selection, were made based on Binacle.Net’s specific use case and cost efficiency.

However, for those without access to a private cloud, the Service Module provides a way to publicly host Binacle.Net while preventing costly requests to calculation endpoints. This module ensures that your public deployment can handle high traffic efficiently, while still protecting resources through rate limiting.

- [How It Works](#how-it-works)
- [API](#api)
- [Configuration Files](#configuration-files)
- [Database](#database)
- [JWT Authentication](#jwt-authentication)

## How It Works
The **Service Module** requires a database to store user information and includes a simple user management API. An admin user is created with preset credentials, and only the admins can manage users.

The module also provides an authentication endpoint, where users can log in to receive a token. This token can be used in subsequent requests to calculation endpoints, allowing authenticated users to bypass the rate limiter and ensure priority access.

## API

Auth
& Users

## Activating the Service Module
To enable the Service Module, set the following environment variable: `SERVICE_MODULE=True`, or modify the `Features.json` file as shown below:

```json
{
  "Features": {
    "SERVICE_MODULE": "True",
    "SWAGGER_UI": "NotSet",
    "UI_MODULE": "NotSet"
  }
}
```

After activation, follow the steps below to fully configure the **Service Module**. All related configuration files can be found in the `ServiceModule` folder at `/app/Config_Files/ServiceModule`.

## Configuration Files

Theese are the configuration files the **Service Module** provides
```text
app
└── Config_Files
    └── ServiceModule
        ├── ConnectionStrings.json
        ├── JwtAuth.json
        ├── RateLimiter.json
        └── Users.json
```


## Database
As stated previously the **Service Module** requires some form of storage to be able to save the users.
Currently the Service module only supports the following database:

- **Azure Storage** (Azure Tables)

To configure the database, you'll need the connection string. Once obtained, you can set it up using one of the following methods:

1. **Environment Variable**: Pass the connection string using the appropriate environment variable for your chosen provider.
2. **Configuration File**: Alternatively, you can modify the ``ConnectionString.json`` file.

Each database provider has its own specific environment variables and JSON configuration section, so ensure you only configure one at a time.

### Azure Storage (Azure Tables)
If you haven't done so already, create an Azure Storage account. The **Service Module** specifically utilizes **Azure Tables** and will automatically create a table named `users`. If you already have a table with this name, ensure it is removed or use a different storage account to avoid conflicts. Additionally, please note that the **Service Module** will not utilize any other features of the storage account.

The **Storage Account** connection string will typically look like this:
```bash
DefaultEndpointsProtocol=https;AccountName=your_account_name;AccountKey=your_account_key;TableEndpoint=https://your_account_name.table.core.windows.net/;
```

Once you have obtained the connection string for your **Azure Storage account** you can configure the **Service Module** using one of the following environment variables:

- `ConnectionStrings__AzureStorage`
- `AZURESTORAGE_CONNECTION_STRING`

Alternatively, you can modify the `ConnectionString.json` file to include the connection string:

```json 
{
  "ConnectionStrings": {
    "AzureStorage":""
  }
}
```

## JWT Authentication
Binacle.Net utilizes stateless JWT tokens to bypass the rate limiter. These tokens are generated through the authentication endpoint and remain valid for a specified duration. To enable the **Service Module** to create these tokens, you must configure several secrets.

The JWT settings are defined in the ``JwtAuth.json`` file, structured as follows:

```json
﻿{
  "JwtAuth": {
    "Issuer": "https://localhost:7194",
    "Audience": "https://localhost:7194",
    "TokenSecret": "ThisIsAVerySecretKeyMeantToBeStoredSecurelyAndNotLikeThisSoPleaseChangeIt",
    "ExpirationInSeconds": 3600
  }
}
```

1. **Issuer**: The URL that represents the entity that issued the token. It’s recommended to use your application’s base URL.
2. **Audience**: The intended recipient of the token. This is usually the same URL as the issuer.
3. **TokenSecret**: A secret key used to sign the JWT. The secret should be long and complex to enhance security.
4. **ExpirationInSeconds**: The duration for which the token is valid, specified in seconds. Adjust this value based on your application's needs, a common setting is 3600 seconds (1 hour).

Alternatively, you can pass all the JWT settings as environment variables using the following.
```bash
JwtAuth__Issuer
JwtAuth__Audience
JwtAuth__ExpirationInSeconds
JwtAuth__TokenSecret
```

You can also choose to set just pass the secret as an environment variable and have everything else in the json. For instance:

```bash
JwtAuth__TokenSecret="ThisIsAVerySecretKeyMeantToBeStoredSecurelyAndNotLikeThisSoPleaseChangeIt"
```

> [!WARNING]
>
> Environment variables take precedence over configuration file settings.

By using environment variables, you can easily manage sensitive information without hardcoding it in your configuration files.

## Users

## Rate Limiter