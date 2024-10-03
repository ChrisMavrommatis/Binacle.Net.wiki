## Contents
The **Service Module** was designed to make Binacle.Net suitable for public environments. It adds crucial features such as rate limiting on calculation endpoints, user management, and authentication, allowing authenticated users to bypass the rate limiter.

Ideally, Binacle.Net should be hosted in a private cloud or environment, as the module was primarily created for its internal needs. Key decisions, such as database selection, were made based on Binacle.Net’s specific use case and cost efficiency.

However, for those without access to a private cloud, the Service Module provides a way to publicly host Binacle.Net while preventing costly requests to calculation endpoints. This module ensures that your public deployment can handle high traffic efficiently, while still protecting resources through rate limiting.

- [How It Works](#how-it-works)
- [API](#api)
- [Configuration Files](#configuration-files)
- [Database](#database)
- [JWT Authentication](#jwt-authentication)
- [Users](#users)
- [Rate Limiter](#rate-limiter)

## How It Works
The **Service Module** requires a database to store user information and includes a simple user management API. An admin user is created with preset credentials, and only the admins can manage users.

The module also provides an authentication endpoint, where users can log in to receive a token. This token can be used in subsequent requests to calculation endpoints, allowing authenticated users to bypass the rate limiter and ensure priority access.

## API
When the Service Module is enabled, the following endpoints become available:

### Authentication:

- `POST /api/auth/token`: Authenticates a user by email and password, returning a JWT token for use in subsequent requests. Include the token in the `Authorization` header as a `Bearer` token.

### User Management:
- `POST /api/users`: Create a new user.
- `PUT /api/users/{email}`: Update user details.
- `PATCH /api/users/{email}`: Change a user's password.
- `DELETE /api/users/{email}: Delete a user.
Only Admin users have access to the user management endpoints. Admins can create, modify, and manage user accounts, including activating or deactivating users. They also have the authority to promote regular users to admin status or demote admins to regular users. Only active users are permitted to access and use the API.

The `DELETE` endpoint performs a soft delete, meaning the user remains in the database but is deactivated. The user cannot be restored, but a new user with the same email can be created.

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

You can also just pass the secret as an environment variable and have everything else in the json. For instance:

```bash
JwtAuth__TokenSecret="ThisIsAVerySecretKeyMeantToBeStoredSecurelyAndNotLikeThisSoPleaseChangeIt"
```

> [!WARNING]
>
> Environment variables take precedence over configuration file settings.

By using environment variables, you can easily manage sensitive information without hardcoding it in your configuration files.

## Users
Since only an admin can manage users, a default admin user is provided out of the box. Here's a look at the `Users.json` file:
```json
{
  "Users": {
    "DefaultAdminUser": "admin@binacle.net:B1n4cl3Adm!n"
  }
}
```
You can change the default admin user if needed by either passing the environment variable `Users__DefaultAdminUser` or directly modifying the `Users.json` file. The format for this value is `{email}:{password}`. The email must be a valid address (although it will never be used for marketing emails), and the password must be at least 10 characters long.

It's recommended to create a new user, promote them to admin, and then deactivate the default admin. The Service Module will always ensure the default admin exists in the database, but it will not enforce whether that account is active. If you accidentally demote yourself and the default admin is inactive, you can either change the default admin user or directly modify the database. This approach is preferable to managing multiple admin accounts unnecessarily.

## Rate Limiter
As mentioned earlier, when the Service Module is activated, it introduces rate limiting on the calculation endpoints. While the rate limiter is preconfigured with default settings, these can be customized to fit your needs.

Here's a look at the `RateLimiter.json` file:

```json
{
  "RateLimiter": {
    "Anonymous" : "SlidingWindow::10/60-10"
  }
}
```

This rate limiter applies only to anonymous users, and it functions globally rather than per user. For example, if it's set to 10 requests per minute, this means that all users—collectively—can only make a total of 10 requests per minute, not per individual.

### Configuration
The limiter format is as follows `{RateLimiterType}::{RateLimiterConfiguration}`
Each rate limiter type has a certain configuration format.
The following rate limiter types are supported
- Fixed Window (`FixedWindow`)
- Sliding Window (`SlidingWindow`)

### Fixed Window
The Fixed Window limiter enforces a fixed number of requests over a defined time period. This means a constant limit is applied, regardless of when requests are made within the window.

The configuration format is: `{Number of requests}/{Time in seconds}`.

In the example `FixedWindow::10/60`

- FixedWindow: This means the limiter is using the fixed window strategy.
- 10: This is the number of allowed requests within the time window.
- 60: This is the duration of the time window, in seconds.

### Sliding Window
The Sliding Window rate limiter is a more adaptive alternative to the Fixed Window approach. 
It allows smoother traffic distribution by dividing the time window into smaller segments, reducing the chance of sudden bursts or idle periods in request handling.

The configuration format is: `{Number of requests}/{Time in seconds}-{Number of segments}`

In the example `SlidingWindow::100/30-3`
- SlidingWindow: This means the limiter is using the sliding window strategy.
- 100: This is the number of allowed requests within the time window.
- 60: This is the duration of the time window, in seconds.
- 3: 3 Segments in total in the in the 60 second time window.

This configuration makes it so that requests processed in expired segments are recycled into the current segment, leading to smoother request handling.

## Conclusion
The **Service Module** enables secure, public-facing use of Binacle.Net by implementing rate limiting, user authentication, and management. While designed for public environments, private hosting is recommended for optimal performance. With flexible configuration options, the **Service Module** helps control access, protect resources, and ensure smooth operations in shared infrastructures.
