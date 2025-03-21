The **Service Module** enables Binacle.Net to function as a managed service in public environments by introducing essential features such as **rate limiting**, **user management**, and **authentication**. Authenticated users can bypass rate limits, ensuring seamless access to calculation endpoints.

> [!Note]
> This module is disabled by default.

While Binacle.Net is best suited for **private cloud hosting**, the Service Module allows for controlled public deployment by balancing performance, cost-effectiveness, and security. It prevents excessive resource consumption and helps manage user access efficiently.

## ⚙️ Configuration
All configuration files for the Service Module are located in `/app/Config_Files/ServiceModule`. 

Below is the file structure:
```text
app
└── Config_Files
    └── ServiceModule
        ├── ConnectionStrings.json
        ├── JwtAuth.json
        ├── RateLimiter.json
        └── Users.json
```

## 🗄️ Database
The Service Module relies on a database to manage users. You must configure a database for proper operation.

🔗 [Learn more about database configuration →](Configuration%3A-Service-Module-‐-Database)

## 🔐 Authentication
The module uses stateless JWT tokens for authentication. Users authenticate using their email and password to receive a token.

🔗 [See authentication details →](Configuration%3A-Service-Module-‐-Authentication)

## 👥 Users
A default admin user is created when the Service Module is first enabled. Admins can manage user access, promote users, and enforce security policies.

🔗 [User management guide →](Configuration%3A-Service-Module-‐-Users)

## 📊 Rate Limiter
Unauthenticated users are rate-limited to prevent excessive requests. Configure rate limits to control usage.

🔗 [Configure rate limiting →](Configuration%3A-Service-Module-‐-Rate-Limiter)

## 📡 API Endpoints
Once enabled, the Service Module exposes the following API endpoints:

### 🔑 Authentication API
- `POST /api/auth/token` – Authenticates a user using email and password, returning a JWT token.<br>
  The token must be included in the Authorization header as a Bearer token for API requests.

### 👥 User Management API (Admin Only)
- `POST /api/users` – Create a new user.
- `PUT /api/users/{email}` – Update user details.
- `PATCH /api/users/{email}` – Change a user’s password.
- `DELETE /api/users/{email}` – Soft-delete a user (users remain in the database but cannot be restored).

## 🔑 User Management Rules
- ✔️ Only admin users can manage other users.
- ✔️ Admins can create, modify, activate, and deactivate accounts.
- ✔️ Admins can promote or demote users.
- ✔️ Only active users can interact with the API.
- ✔️ Deleting a user is a soft delete – the user remains in the database but cannot be restored.
- ✔️ A new user with the same email can be created after deletion.

## 🔧 Activating the Service Module
To enable the Service Module, use one of the following methods:

1. 🏗️ **Environment Variable**: `SERVICE_MODULE=True`
2. 🛠️ **Production Overrides**: Create or update the `Features.Production.json` file with the following content:
```json
{
  "Features": {
    "SERVICE_MODULE": "True"
  }
}
```
