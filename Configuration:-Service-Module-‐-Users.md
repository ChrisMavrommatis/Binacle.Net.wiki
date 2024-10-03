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