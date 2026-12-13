# Csla.Data.SqlClient and Microsoft.Data.SqlClient 8 (CSLA 11)

This document applies to CSLA 11. The `Csla.Data.SqlClient` package (`SafeSqlDataReader` for SQL Server) references `Microsoft.Data.SqlClient` **8.0.0**, so every application that uses it gets SqlClient 8 or later. It no longer references `Azure.Identity`. This affects Microsoft Entra ID (Azure AD) authentication and some connection defaults. Data access code that uses `SqlConnection`, `SqlCommand` and `SafeSqlDataReader` doesn't change.

## Summary for code generation

* Use `Microsoft.Data.SqlClient` (not `System.Data.SqlClient`) with `Csla.Data.SqlClient`. Don't reference a `Microsoft.Data.SqlClient` version lower than 8.0.0 (NuGet reports a package downgrade).
* If a connection string uses `Authentication=Active Directory ...` (`Active Directory Default`, `Active Directory Managed Identity`, `Active Directory Interactive`, `Active Directory Service Principal`, ...), add the `Microsoft.Data.SqlClient.Extensions.Azure` package, version **8.x**, to the application that opens the connection (the data portal server, or the app itself with a local data portal). Without it the app builds but opening the connection fails at run time with an error that names the missing package.
* SQL Server authentication (`User ID`/`Password`) and Windows integrated authentication (`Integrated Security=true`) need no extra package.
* If your code uses `Azure.Identity` types directly (for example `DefaultAzureCredential` to get an access token), reference `Azure.Identity` yourself; it no longer comes through `Csla.Data.SqlClient`.
* `MultiSubnetFailover` now defaults to `true` for eligible TCP connections, and time spent waiting for a pooled connection counts against `Connect Timeout`. Set `MultiSubnetFailover=False` or raise `Connect Timeout` in the connection string if you relied on the old behavior.
* SQL Server 2005 and `Type System Version=SQL Server 2005` are no longer supported.

## Entra ID authentication

```xml
<!-- Data access / server project -->
<ItemGroup>
  <PackageReference Include="Csla.Data.SqlClient" Version="11.0.0" />
  <PackageReference Include="Microsoft.Data.SqlClient.Extensions.Azure" Version="8.0.0" />
</ItemGroup>
```

Use the same major version (8.x) of `Microsoft.Data.SqlClient.Extensions.Azure` as `Microsoft.Data.SqlClient`.

```json
{
  "ConnectionStrings": {
    "Orders": "Server=tcp:myserver.database.windows.net;Database=Orders;Authentication=Active Directory Default;Encrypt=True"
  }
}
```

```csharp
using Csla.Data.SqlClient;
using Microsoft.Data.SqlClient;

public class OrderDal(IConfiguration configuration) : IOrderDal
{
    public async Task<OrderData?> GetAsync(int id, CancellationToken ct)
    {
        await using var connection = new SqlConnection(configuration.GetConnectionString("Orders"));
        await connection.OpenAsync(ct);   // fails at run time here if Extensions.Azure is missing
        await using var command = connection.CreateCommand();
        command.CommandText = "SELECT Id, CustomerName FROM Orders WHERE Id = @Id";
        command.Parameters.AddWithValue("@Id", id);

        await using var reader = new SafeSqlDataReader(await command.ExecuteReaderAsync(ct));
        if (!await reader.ReadAsync(ct))
            return null;
        return new OrderData
        {
            Id = await reader.GetInt32Async("Id", ct),
            CustomerName = await reader.GetStringAsync("CustomerName", ct)
        };
    }
}
```

## Common mistakes

| Symptom | Cause | Fix |
|---|---|---|
| Opening the connection throws an error naming `Microsoft.Data.SqlClient.Extensions.Azure` | `Authentication=Active Directory ...` without the Azure extension package | Add `Microsoft.Data.SqlClient.Extensions.Azure` 8.x to the app that opens the connection |
| `NU1605` package downgrade for `Microsoft.Data.SqlClient` | The app references SqlClient 5.x/6.x/7.x directly | Raise the reference to 8.0.0 or later, or remove it |
| `CS0246` for `DefaultAzureCredential` after upgrading | `Azure.Identity` came in transitively before | Reference `Azure.Identity` directly |
| Connections time out under load where they didn't before | Pool wait now counts against `Connect Timeout` | Raise `Connect Timeout` or `Max Pool Size`, or shorten how long connections are held |

## Related

* `SafeDataReader.md` - `SafeDataReader` and `SafeSqlDataReader`, async members
* `Data-Access.md` - data access layer patterns
* `UpgradingToCsla11.md` - all CSLA 10 to 11 changes
