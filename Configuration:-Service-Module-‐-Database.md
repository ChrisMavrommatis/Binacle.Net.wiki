The Service Module requires a storage solution to save user data.

## 📋 Supported Databases
- Azure Storage (Azure Tables)

## 🛠️ Configuration
The database is configured via the `ConnectionStrings.json` file.

Below is the default configuration:
```json
{
  "ConnectionStrings": {
    "AzureStorage": ""
  }
}
```
> [!Warning]
> Ensure only one database provider is configured at a time.

## 🔑 Connection Strings 
Connection strings have an additional environment variable specific to each connection string.
For example, the order of precedence for the Azure Storage connection string is as follows:

1. **Environment Variable**: `ConnectionStrings__AzureStorage`
2. **Production Override**: `ConnectionStrings.Production.json`
3. **Configuration File**: `ConnectionStrings.json` (_not recomended_)
4. **Connection String Environment Variable**. `AZURESTORAGE_CONNECTION_STRING`

The Service Module will use the highest-priority configuration method it can find.

---

## 🏢 Azure Storage (Azure Tables)
To use Azure Storage, create an Azure Storage account if you haven't already. The Service Module specifically interacts with Azure Tables and will automatically create a table named `users`. If a table with this name already exists, ensure there are no conflicts or use a different storage account.

> [!Note]
> The Service Module only interacts with the Azure Tables service and does not use other features of the storage account.

A typical Azure Storage connection string looks like this:
```bash
DefaultEndpointsProtocol=https;AccountName=your_account_name;AccountKey=your_account_key;TableEndpoint=https://your_account_name.table.core.windows.net/;
```