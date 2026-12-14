# Async Data Access with TransactionScope

This document explains how to use `TransactionScope` transactions with `async` data portal operation methods and async data access code, and how to share one database connection so the transaction doesn't escalate to the Distributed Transaction Coordinator (DTC). It applies to CSLA 9, 10 and 11. For the full `[Transactional]` reference in CSLA 11, see `v11/TransactionScopeFactory.md`.

## The problem: the transaction doesn't flow across await

`System.Transactions.TransactionScope` uses `TransactionScopeAsyncFlowOption.Suppress` unless you say otherwise. With `Suppress`, the ambient transaction (`Transaction.Current`) is tied to the thread, not to the async flow. After an `await` resumes on another thread:

* `Transaction.Current` is `null` (or a different transaction), so connections opened or commands run after that point are not part of the transaction.
* Disposing the scope on a different thread than the one that created it throws an `InvalidOperationException` ("A TransactionScope must be disposed on the same thread that it was created").

CSLA uses the same default. `DataOptions.DefaultTransactionAsyncFlowOption` is `TransactionScopeAsyncFlowOption.Suppress`, so a method marked `[Transactional(TransactionalTypes.TransactionScope)]` that awaits inside the transaction has this problem unless you enable async flow.

The symptoms are typically data that is not rolled back when an exception occurs, unexpected escalation to DTC, or the exception above when the operation ends.

## The fix: enable TransactionScopeAsyncFlowOption

Use `TransactionScopeAsyncFlowOption.Enabled` (namespace `System.Transactions`). There are three places to set it.

### Globally, for every [Transactional] method

Set the default in the CSLA configuration. This is the recommended approach, because it fixes every transactional operation at once, including ones that are still synchronous. Enabling flow has no downside for synchronous code.

```csharp
using System.Transactions;
using Csla.Configuration;

services.AddCsla(o =>
  o.DataOptions.DefaultTransactionAsyncFlowOption = TransactionScopeAsyncFlowOption.Enabled);
```

The same setting through the `Data` configuration method:

```csharp
services.AddCsla(o => o
  .Data(d => d.DefaultTransactionAsyncFlowOption = TransactionScopeAsyncFlowOption.Enabled));
```

Set it wherever the server-side data portal runs: the application server for a remote data portal, or the client app when the data portal runs locally (1- or 2-tier).

> **CSLA 9 and 10:** the `DataOptions` defaults are stored in static fields shared by all `CslaOptions` instances, and `TransactionalAttribute` copies the defaults when the attribute is first created. Set the default during startup, before any data portal operation runs. In CSLA 11 the defaults are per `CslaOptions` instance and are read when each transaction is created.

### Per method, with the TransactionalAttribute

Use a `TransactionalAttribute` constructor overload that takes an `asyncFlowOption`:

```csharp
using System.Threading.Tasks;
using System.Transactions;
using Csla;

[Transactional(TransactionalTypes.TransactionScope, TransactionIsolationLevel.ReadCommitted,
  TransactionScopeAsyncFlowOption.Enabled)]
[Update]
private async Task Update([Inject] IOrderDal dal)
{
  await dal.UpdateAsync(Id, CustomerName);
  await FieldManager.UpdateChildrenAsync(this);
}
```

There is also an overload that takes a timeout:

```csharp
[Transactional(TransactionalTypes.TransactionScope, TransactionIsolationLevel.ReadCommitted, 120,
  TransactionScopeAsyncFlowOption.Enabled)]
```

### When you create the TransactionScope yourself

If your code creates `TransactionScope` objects directly (for example in a DAL or in a method using `TransactionalTypes.Manual`), pass `TransactionScopeAsyncFlowOption.Enabled` to the constructor:

```csharp
using System.Transactions;

using var scope = new TransactionScope(
  TransactionScopeOption.Required,
  new TransactionOptions { IsolationLevel = IsolationLevel.ReadCommitted },
  TransactionScopeAsyncFlowOption.Enabled);

await dal.InsertOrderAsync(order);
await dal.InsertLinesAsync(order.Lines);

scope.Complete();
```

In CSLA 11 you can also control how the data portal creates the scope by registering a custom `ITransactionScopeFactory` (see `v11/TransactionScopeFactory.md`).

## Avoiding DTC escalation: share one connection

A transaction escalates to a distributed (DTC) transaction when more than one connection is enlisted in it at the same time, or when connections to different resources are enlisted. On .NET (Core) distributed transactions are only supported on Windows, so escalation usually fails with an exception instead of silently using DTC.

The simplest way to avoid escalation is a scoped connection (or a scoped connection factory) that returns one shared, open connection for the whole data portal operation:

```csharp
using Microsoft.Data.SqlClient;

public interface IDbConnectionFactory
{
  SqlConnection GetConnection();
}

public sealed class ScopedDbConnectionFactory(IConfiguration configuration)
  : IDbConnectionFactory, IDisposable
{
  private SqlConnection? _connection;

  public SqlConnection GetConnection()
  {
    if (_connection is null)
    {
      _connection = new SqlConnection(configuration.GetConnectionString("AppDb"));
      _connection.Open(); // enlists in Transaction.Current, if there is one
    }
    return _connection;
  }

  public void Dispose() => _connection?.Dispose();
}

// registration
services.AddScoped<IDbConnectionFactory, ScopedDbConnectionFactory>();
```

The data portal creates a DI scope for each root data portal call. Child data portal operations, and nested server-side data portal calls made from the same operation, run in that same scope, so they all get the same connection. One connection that is opened once and enlisted once never escalates.

A connection enlists in the ambient transaction when it is opened. Open it lazily, inside the transaction (as the factory above does), rather than in a constructor that may run before the `TransactionScope` exists.

## Converting sync data access to async incrementally

Once async flow is enabled, synchronous and asynchronous code can share the same connection and the same transaction. That means a large code base does not have to be converted all at once: convert one root object graph at a time, starting with whatever benefits most.

Things to watch for during the conversion:

* **No concurrent commands on the shared connection.** Don't use `Task.WhenAll` over child fetches or updates that use the same connection. Await them one at a time, as the synchronous code did. A single connection can't run two commands at once (without MARS).
* **Close data readers before the next command.** Close or dispose each data reader before running the next command on that connection, as before.
* **Convert from the top down.** Make the root's `[Fetch]`/`[Update]` methods async first, then its children. Avoid `.Result` or `.Wait()` on async data access in between, because that is where deadlocks and thread-affinity problems come back.

## When you need a second connection

A second, independent connection is only needed when some work must not be part of the main transaction. A common example is audit logging that must be committed even when the main transaction rolls back. Register a separate connection for it (for example as a keyed service) and create it under `TransactionScopeOption.Suppress`, or use a connection string with `Enlist=false`, so it never joins the main transaction or causes escalation:

```csharp
using System.Transactions;

using (new TransactionScope(TransactionScopeOption.Suppress, TransactionScopeAsyncFlowOption.Enabled))
{
  await auditLog.WriteAsync(entry); // uses its own connection, outside the main transaction
}
```

For the main transactional work, a single scoped connection is the right model.

## Summary

| Situation | What to do |
|---|---|
| `async` operation methods with `[Transactional(TransactionalTypes.TransactionScope)]` | Set `DataOptions.DefaultTransactionAsyncFlowOption = TransactionScopeAsyncFlowOption.Enabled`, or pass `Enabled` on the attribute |
| Code that creates `TransactionScope` itself | Pass `TransactionScopeAsyncFlowOption.Enabled` to the constructor |
| Transaction escalates to DTC | Share one scoped, open connection per data portal operation |
| Work that must commit even if the main transaction rolls back | Use a separate connection under `TransactionScopeOption.Suppress` or `Enlist=false` |
