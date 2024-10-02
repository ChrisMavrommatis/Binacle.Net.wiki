The **Service Module** was designed to make Binacle.Net suitable for public environments. It adds crucial features such as rate limiting on calculation endpoints, user management, and authentication, allowing authenticated users to bypass the rate limiter.

Ideally, Binacle.Net should be hosted in a private cloud or environment, as the module was primarily created for its internal needs. Key decisions, such as database selection, were made based on Binacle.Net’s specific use case and cost efficiency.

However, for those without access to a private cloud, the Service Module provides a way to publicly host Binacle.Net while preventing costly requests to calculation endpoints. This module ensures that your public deployment can handle high traffic efficiently, while still protecting resources through rate limiting.

## How It Works
The **Service Module** requires a database to store user information and includes a simple user management API. An admin user is created with preset credentials, and only the admins can manage users.

The module also provides an authentication endpoint, where users can log in to receive a token. This token can be used in subsequent requests to calculation endpoints, allowing authenticated users to bypass the rate limiter and ensure priority access.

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

Theese are the configurationfiles the **Service Module** provides
```dir
app
└── Config_Files
    └── ServiceModule
        ├── ConnectionStrings.json
        ├── JwtAuth.json
        ├── RateLimiter.json
        └── Users.json
```


## Database
As stated previously the Service Module requires some form of storage to be able to save the users.
Currently the Service module only supports the following database:

- Azure Storage (Azure Tables)

To configure the database, you'll need the connection string. Once obtained, you can set it up using one of the following methods:

1. **Environment Variable**: Pass the connection string using the appropriate environment variable for your chosen provider.
2. **Configuration File**: Alternatively, you can modify the ``ConnectionString.json`` file.

Each database provider has its own specific environment variables and JSON configuration section, so ensure you only configure one at a time.

### Azure Storage (Azure Tables)
If you haven't done so already, create an Azure Storage account. The **Service Module** specifically utilizes **Azure Tables** and will automatically create a table named `users`. If you already have a table with this name, ensure it is removed or use a different storage account to avoid conflicts. Additionally, please note that the **Service Module** will not utilize any other features of the storage account.

The Storage Account connection string will typically look like this:
```
DefaultEndpointsProtocol=https;AccountName=your_account_name;AccountKey=your_account_key;TableEndpoint=https://your_account_name.table.core.windows.net/;
```

Once you have obtained the connection string for your Azure Storage account you can configure the Service Module using one of the following environment variables:

- `ConnectionStrings__AzureStorage`
- `AZURESTORAGE_CONNECTION_STRING`

Alternatively, you can modify the ConnectionString.json file to include the connection string:

```json 
{
  "ConnectionStrings": {
    "AzureStorage":""
  }
}
```

## JWT Authentication
Binacle.Net uses stateless JWT tokens to bypass the rate limiter.
