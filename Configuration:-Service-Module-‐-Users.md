Since only an admin can manage users, a default admin user is provided by default. Here's the structure of the `Users.json` file:

```json
{
  "Users": {
    "DefaultAdminUser": "admin@binacle.net:B1n4cl3Adm!n"
  }
}
```
You can update the default admin user by either setting the environment variable `Users__DefaultAdminUser` or modifying the `Users.json` file directly. The format is `{email}:{password}`. The email must be a valid address (it will only be used as a username), and the password must be at least 10 characters long.

It is recommended to create a new user, promote them to admin, and then deactivate the default admin. The Service Module ensures the default admin user always exists in the database, but it does not require the account to be active. If you accidentally demote yourself while the default admin is inactive, you can either change the default admin's credentials or directly modify the database. This is a more efficient way of recovering access rather than managing multiple admin accounts.