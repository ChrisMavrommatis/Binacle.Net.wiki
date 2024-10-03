## Contents
As stated previously the **Service Module** requires some form of storage to be able to save the users.

- [Suported Databases](#supported-databases)
- [Azure Storage](#azure-storage-azure-tables)

## Supported Databases
Currently the Service module only supports the following database:

- **Azure Storage** (Azure Tables)

To configure the database, you'll need the connection string. Once obtained, you can set it up using one of the following methods:

1. **Environment Variable**: Pass the connection string using the appropriate environment variable for your chosen provider.
2. **Configuration File**: Alternatively, you can modify the ``ConnectionString.json`` file.

Each database provider has its own specific environment variables and JSON configuration section, so ensure you only configure one at a time.

## Azure Storage (Azure Tables)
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