The **Service Module** was designed to make Binacle.Net suitable for public environments. It adds crucial features such as rate limiting on calculation endpoints, user management, and authentication, allowing authenticated users to bypass the rate limiter.

Ideally, Binacle.Net should be hosted in a private cloud or environment, as the module was primarily created for its internal needs. Key decisions, such as database selection, were made based on Binacle.Net’s specific use case and cost efficiency.

However, for those without access to a private cloud, the Service Module provides a way to publicly host Binacle.Net while preventing costly requests to calculation endpoints. This module ensures that your public deployment can handle high traffic efficiently, while still protecting resources through rate limiting.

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

## Configuring the Service Module
To configure the service module you need 

- [Database](configuration%3A-service-module---database)
- [Authentication](configuration%3A-service-module---authentication)
- [Users](configuration%3A-service-module---users)
- [Rate Limiter](configuration%3A-service-module---rate-limiter)