The Service Module enables Binacle.Net to function as a managed service in public environments, providing:
- ✅ Rate limiting
- ✅ User management
- ✅ Authentication

Authenticated users can bypass rate limits, ensuring seamless access to API endpoints.

> [!Note]
> This module is disabled by default.

While Binacle.Net is primarily designed for private cloud hosting, the Service Module enables controlled public deployment by balancing performance, security, and cost-effectiveness.

## ⚙️ Configuration
All configuration files for the Service Module are located in the `/app/Config_Files/ServiceModule` directory. 

### 📑 Directory Structure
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
The module uses **stateless JWT tokens** for authentication. Users authenticate using their **email and password** to receive a token.

🔗 [See authentication configuration →](Configuration%3A-Service-Module-‐-Authentication)

## 👥 Users
When the Service Module is first enabled, a default admin user is created. 

🔗 [Users configuration guide →](Configuration%3A-Service-Module-‐-Users)

## 📊 Rate Limiter
To prevent excessive requests, unauthenticated users are rate-limited.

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
To enable the Service Module, set the environment variable:
```bash
SERVICE_MODULE=True
```

