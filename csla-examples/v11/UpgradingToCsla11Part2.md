# Upgrading from CSLA 10 to CSLA 11 (part 2)

Part 2 of the CSLA 10 to 11 upgrade guide: transactions, authorization, business rules, serialization, data access, RabbitMQ, ASP.NET Core and Blazor, view models, removals, trimming and analyzers. The upgrade checklist and the project, data portal, property and collection changes are in [UpgradingToCsla11.md](UpgradingToCsla11.md).

## Transaction changes

See [TransactionScopeFactory.md](TransactionScopeFactory.md) for the full transaction documentation. The breaking changes are:

### TransactionalAttribute values are resolved at runtime

In CSLA 10, the `TransactionalAttribute` constructor copied the `DataOptions` defaults into the attribute. Because CSLA caches attributes, later configuration changes were ignored. In CSLA 11 the attribute keeps unspecified values unspecified, and they are resolved from `DataOptions` when the transaction is created.

| Property | CSLA 10 | CSLA 11 |
|---|---|---|
| `TransactionIsolationLevel` | `TransactionIsolationLevel`, copied from `DataOptions` if not given | `TransactionIsolationLevel`, `Unspecified` if not given |
| `TimeoutInSeconds` | `int`, copied from `DataOptions` | `int?`, `null` if not given |
| `AsyncFlowOption` | `TransactionScopeAsyncFlowOption`, copied from `DataOptions` | `TransactionScopeAsyncFlowOption?`, `null` if not given |

Usage of the attribute on methods does not change. Only code that **reads** these properties must handle `null`:

```csharp
// Before
TimeSpan timeout = TimeSpan.FromSeconds(attribute.TimeoutInSeconds);
var flow = attribute.AsyncFlowOption;

// After
TimeSpan timeout = TimeSpan.FromSeconds(attribute.TimeoutInSeconds ?? dataOptions.DefaultTransactionTimeoutInSeconds);
var flow = attribute.AsyncFlowOption ?? dataOptions.DefaultTransactionAsyncFlowOption;
```

### DataOptions defaults are per instance

`DataOptions.DefaultTransactionIsolationLevel`, `DefaultTransactionTimeoutInSeconds` and `DefaultTransactionAsyncFlowOption` were stored in static fields shared by every `CslaOptions` instance. They are now ordinary per-instance properties. Set them through `AddCsla` configuration on each host that needs them; one host's settings no longer leak into another (for example between test hosts).

```csharp
services.AddCsla(o => o
  .Data(d => d.DefaultTransactionIsolationLevel = TransactionIsolationLevel.ReadCommitted));
```

### ITransactionScopeFactory and the TransactionalDataPortal constructor

The server-side data portal now gets its `TransactionScope` from an `ITransactionScopeFactory` service (default `DefaultTransactionScopeFactory`). Register your own with `AddServerSideDataPortal(s => s.RegisterTransactionScopeFactory<T>())` to control timeouts or isolation per operation.

The `TransactionalDataPortal` constructor changed. Only code that constructs it directly (custom data portal servers, some tests) is affected:

```csharp
// Before
var portal = new TransactionalDataPortal(broker, transactionalAttribute);

// After
var context = new TransactionScopeFactoryContext(objectType, DataPortalOperations.Fetch, methodInfo, transactionalAttribute);
var portal = new TransactionalDataPortal(broker, transactionScopeFactory, context);
```

### EnterpriseServices isolation level (.NET Framework only)

With `TransactionalTypes.EnterpriseServices`, an unspecified isolation level now uses `DataOptions.DefaultTransactionIsolationLevel`, and `Serializable` if that is also unspecified. CSLA 10 threw `ArgumentOutOfRangeException` in this case.

## IsSavable and async authorization rules

In CSLA 11, `IsSavable` on `BusinessBase`, `BusinessListBase` and `BusinessBindingListBase` evaluates the per-type authorization rule (`CreateObject`, `EditObject` or `DeleteObject`) through `HasPermissionAsync`, so truly asynchronous rules (`IAuthorizationRuleAsync`, for example a subclass of `AuthorizationRuleAsync` that awaits a service) are supported. This changes behavior only when such a rule does not complete synchronously:

* **Sync rules, or async rules that complete synchronously:** unchanged. They are evaluated on every read of `IsSavable` and never make the object busy.
* **Async rule still running:** the first read of `IsSavable` starts the rule, **marks the object busy** (raising `BusyChanged` synchronously, from inside the `IsSavable` getter) and returns `false`.
* **When the rule completes:** the result is cached for that action and user, the object is marked idle, and a property change for `IsSavable` is raised. Later reads return the cached result. The cache is reset when the action (new, existing or deleted) or the user changes, but not on other property edits.
* **Rule fails:** `IsSavable` is `false` and the object raises `UnhandledAsyncException`.
* **Saving while the check is running** throws `InvalidOperationException` with the `BusyObjectsMayNotBeSaved` message ("Objects that are marked busy may not be saved"), the same as when async business rules are running.

```csharp
public class CanEditCustomerRule() : AuthorizationRuleAsync(AuthorizationActions.EditObject)
{
  protected override async Task ExecuteAsync(IAuthorizationContext context, CancellationToken ct)
  {
    var service = context.ApplicationContext.GetRequiredService<IPermissionService>();
    context.HasPermission = await service.CanEditCustomersAsync(context.ApplicationContext.User, ct);
  }
}
```

What to check in your code:

* Code that handles `BusyChanged` or `PropertyChanged` must tolerate events raised while reading `IsSavable`.
* Code that reads `IsSavable` and then immediately calls `Save()`/`SaveAsync()` should wait for the object to be idle first:

```csharp
if (!customer.IsSavable && customer.IsBusy)
  await customer.WaitForIdle();
if (customer.IsSavable)
  customer = await customer.SaveAsync();
```

* The XAML `ViewModelBase` and `ObjectStatus`, the Blazor `ViewModel` (its `SaveAsync` waits for the object to become idle), and `WaitForIdle()` already handle the busy state, so data-bound UIs need no changes.

Related changes from the same work:

* `ViewModelBase`, `ObjectStatus` and the Blazor `ViewModel` evaluate per-type and per-instance authorization with `HasPermissionAsync`, so async authorization rules no longer crash them. With synchronous rules the values are still set before the calling method returns.
* The synchronous `BusinessRules.HasPermission` now runs async authorization rules that complete synchronously. For an async rule that does not complete synchronously it throws `InvalidOperationException` telling you to use `BusinessRules.HasPermissionAsync` (CSLA 10 threw `ArgumentOutOfRangeException` for any async rule).

## Optional: strongly typed data portal calls

CSLA 11 can generate strongly typed extension methods for `IDataPortal<T>` and `IChildDataPortal<T>`. This is opt-in and not required for the upgrade:

```csharp
[DataPortalExtensions(Prefix = "Portal")]
public partial class PersonEdit : BusinessBase<PersonEdit>
{
  [Fetch]
  private async Task Fetch(int id, [Inject] IPersonDal dal) { /* ... */ }
}

// Before
var person = await portal.FetchAsync(42);
// After (compiler-checked criteria)
var person = await portal.PortalFetchAsync(42);
```

Once enabled, analyzer CSLA0025 (warning) flags untyped calls that a generated method can replace, with a code fix. It also flags calls in `.razor`/`.cshtml` files (change those by hand; no code fix there) and calls for business classes in a referenced assembly (rebuild that assembly with the current `Csla` package first). See [DataPortalExtensions.md](DataPortalExtensions.md). If you used Stefan Ossendorf's `Csla.DataPortalExtensions` package, switch to the built-in generator.

That package's `CreateAndExecuteCommand(...)` methods have a built-in equivalent in **CSLA 11.0.1 and later** (not in 11.0.0). Its execute methods that take a command object have none: call `portal.ExecuteAsync(command)`.

```csharp
// Before (Csla.DataPortalExtensions package)
var command = await portal.CreateAndExecuteCommand("4711", true);
// After (built-in generator, Prefix = "Portal")
var command = await portal.PortalCreateAndExecuteAsync("4711", true);
```

Do not replace it with `portal.PortalExecuteAsync()`: that compiles, but executes a new command without calling `[Create]`.

## Blazor sessions are purged automatically

When Blazor state management is on (`UseInMemoryApplicationContextManager = false`), the server keeps each user's session in the `ISessionStore` until something calls `ISessionManager.PurgeSessions`. In CSLA 10 the app had to schedule that call itself, and sessions were never removed otherwise. In CSLA 11, `AddServerSideBlazor` registers a hosted background service that does it, on by default, and **removes sessions that haven't been touched for 1 hour**:

```csharp
// Before: app-specific timer or hosted service
sessionManager.PurgeSessions(TimeSpan.FromHours(1));

// After: nothing to write; change the defaults if needed
builder.Services.AddCsla(o => o
  .AddAspNetCore()
  .AddServerSideBlazor(b =>
  {
    b.UseInMemoryApplicationContextManager = false;
    b.SessionPurgeInterval = TimeSpan.FromMinutes(5);  // default: 5 minutes
    b.SessionExpiration = TimeSpan.FromHours(1);       // default: 1 hour
    // b.PurgeExpiredSessions = false;                 // to keep purging yourself
  }));
```

* If users can be idle for more than an hour and should keep their session, raise `SessionExpiration`.
* If the app already calls `PurgeSessions` on a schedule, remove that code or set `PurgeExpiredSessions = false`. Running both is harmless, but the shorter expiration wins.
* `SessionPurgeInterval` must be from 1 millisecond to about 49.7 days, and `SessionExpiration` must be greater than zero, or `AddServerSideBlazor` throws `ArgumentOutOfRangeException`.

See "Purging Expired Sessions" in [BlazorConfiguration.md](../BlazorConfiguration.md#purging-expired-sessions-csla-11) for how the service behaves.

## `CheckRules()` runs rules as a batch

`BusinessRules.CheckRules()` and `CheckRulesAsync()` now:

1. run object-level rules first;
2. run every property rule once, in priority order **across all properties** (CSLA 10 only ordered by priority within one property);
3. rerun only the rules of properties changed through `context.AddOutValue`, and the rules that use those properties as inputs; with `CascadeOnDirtyProperties = true`, repeat until nothing changes, and throw `InvalidOperationException` after `MaxRerunPasses` passes (default 100) instead of overflowing the stack.

What breaks:

* A rule that changes another property by writing to the target object (not `AddOutValue`) no longer triggers the dependent rules during `CheckRules()`. Change it to use `context.AddOutValue`.
* Rules of `AffectedProperties` don't rerun on their own in `CheckRules()`.
* `CascadeIfDirty` has no effect in `CheckRules()` (it still applies to `CheckRules(property)`).
* Tests that assert how many times a rule ran, or in what order across properties, need updating.

`CheckRules(property)`, the rules that run when a property is set, and `CheckObjectRules()` are unchanged.

```csharp
// Configure the batch runner (default)
services.AddCsla(o => o.Rules(r => r.UseBatchCheckRules(b => b.MaxRerunPasses = 200)));

// Temporarily keep the CSLA 10 behavior; will be removed in a future version
services.AddCsla(o => o.Rules(r => r.UseLegacyCheckRules()));
```

See [CheckRulesExecution.md](CheckRulesExecution.md).

## Sequential async rules

`IBusinessRuleBase` has a new `IsSequential` property. Rules that inherit `BusinessRuleBase` (`BusinessRule`, `BusinessRuleAsync`, the built-in rules) already have it. A custom implementation of `IBusinessRuleBase`, `IBusinessRule` or `IBusinessRuleAsync` that doesn't inherit `BusinessRuleBase` must add it:

```csharp
public bool IsSequential => !IsAsync;   // true for a sync rule, false for an async rule
```

Optional: set `IsSequential = true` on a `BusinessRuleAsync` so later rules (for every property) wait for it and short-circuit on its result, like a sync rule:

```csharp
BusinessRules.AddRule(new CustomerExists(CustomerIdProperty) { Priority = 1, IsSequential = true });
```

With the batch runner, `CheckRulesAsync()` and `CheckRulesAsync(property)` also return the properties affected by the async rules they started. See [SequentialAsyncRules.md](SequentialAsyncRules.md).

## Async rule completion reports idle last

When an async rule completes, the object now raises, in this order: `PropertyChanged` for the rule's properties, the `IsSelfValid`/`IsValid`/`IsSavable` changes, `ValidationComplete`, and only then `BusyChanged(property, false)` and the `IsSelfBusy`/`IsBusy` changes.

What to check:

* Handlers of `PropertyChanged`, `ValidationComplete` and `IsValid` changes now see `IsBusy == true` and `IsPropertyBusy(property) == true` for the completing rule.
* Code after `await WaitForIdle()` or `await CheckRulesAsync()` always continues asynchronously, after all completion notifications. It is now safe to dispose a DI scope there. Don't dispose resources the object uses from inside the idle notification handlers.
* Custom `IHostRules` implementations: `RuleComplete(IPropertyInfo)` no longer raises `BusyChanged`. Add `PropertyIdle(IPropertyInfo)` and raise your busy notification there.
* A `CommandBase` returned by a create, fetch or execute waits on the server until the objects in its managed properties are idle (fails with `TimeoutException` after `DefaultWaitForIdleTimeoutInSeconds`). Objects held in private fields aren't covered; await them in the operation method.

## Calculated properties and `[DoNotSerialize]`

Replace this CSLA 10 workaround:

```csharp
// CSLA 10: calculated values made a freshly fetched object dirty
[Fetch]
private async Task Fetch(int id, [Inject] IOrderDal dal)
{
  // ... load properties
  await BusinessRules.CheckRulesAsync();
  MarkOld();   // or MarkClean(), only to undo dirtiness from calculated values
}
```

with `[CalculatedProperty]` on the rule-calculated property, and remove the extra `MarkOld()`/`MarkClean()`:

```csharp
[CalculatedProperty]
public partial decimal Total { get; private set; }   // CSLA0026: no setter or a private setter
```

A calculated property is not serialized, never marks the object dirty, and is recalculated by its rules after deserialization. Only in `BusinessBase` types (CSLA0027). See [CalculatedProperties.md](CalculatedProperties.md).

Also:

* `IPropertyInfo` has a new `IsCalculated` member. Custom `IPropertyInfo` implementations (not derived from `PropertyInfo<T>`) must add it; return `false` to keep CSLA 10 behavior.
* A `[DoNotSerialize]` property (or one registered with `isSerializable: false`) that holds an object value, such as a child object or `MobileList<T>`, is no longer serialized, and stays excluded after `CancelEdit`. Remove the attribute if the value must reach the other side of the data portal.

## `LazyGetPropertyAsync` and `LazyReadPropertyAsync` take a factory

The overloads that take a `Task<P>` are obsolete (CS0618). Pass a `Func<Task<P>>`; it only runs when the value isn't loaded and isn't loading, so the `FieldManager.FieldExists` / `PropertyIsLoading` guard and its CSLA0007 suppression go away:

```csharp
// CSLA 10
public ShipmentInfo? Shipment
{
  get
  {
    if (FieldManager.FieldExists(ShipmentProperty) || PropertyIsLoading(ShipmentProperty))
      return GetProperty(ShipmentProperty);
    return LazyGetPropertyAsync(ShipmentProperty,
      ApplicationContext.GetRequiredService<IChildDataPortal<ShipmentInfo>>().FetchChildAsync(Id));
  }
}

// CSLA 11
public ShipmentInfo? Shipment =>
  LazyGetPropertyAsync(ShipmentProperty,
    () => ApplicationContext.GetRequiredService<IChildDataPortal<ShipmentInfo>>().FetchChildAsync(Id));
```

* Passing `null` as the second argument no longer compiles (CS0121).
* A factory (or `Task<P>`) that fails raises `UnhandledAsyncException` and the getter returns the default value; the next read tries again. It no longer throws `InvalidOperationException` from the getter.

See [NullableProperties.md](NullableProperties.md).

## CSLA0007 reports more property getters

* **New warnings:** expression-bodied getters that call a property method inside another call, such as `public string Name => GetProperty(NameProperty).ToUpper();`. Move the logic into a separate plain property or a business rule, or suppress with a justification. Builds with `TreatWarningsAsErrors` fail until fixed.
* **Fewer warnings:** `get => GetProperty(NameProperty)!;` is no longer reported. Remove those suppressions.
* The warning is reported on the accessor's expression or body rather than the whole accessor, so a `[SuppressMessage]` scoped to the old location may need moving.
* Generated `[CslaImplementProperties]` properties are no longer wrapped in `#pragma warning disable CSLA0007`; they don't produce warnings.

## Custom serializers can be declared with attributes

Optional. Existing `CustomSerializers.Add(new TypeMap<T, S>(...))` registration keeps working, and is still required for generic types. To let analyzer CSLA0010 see your serializers, declare them and register each declaring assembly:

```csharp
[MobileSerializer(typeof(MoneySerializer))]        // on a type you own
public class Money { /* ... */ }

[MobileSerializerFor(typeof(ThirdParty.Widget))]    // on a serializer, for a type you don't own
public class WidgetSerializer : IMobileSerializer { /* ... */ }

builder.Services.AddCsla(o => o
  .Serialization(s => s
    .UseMobileFormatter(m => m.AddCustomSerializers(typeof(Money).Assembly))));
```

An assembly that isn't passed to `AddCustomSerializers` satisfies the analyzer but fails at run time. New analyzers: CSLA0028 (invalid declaration), CSLA0029 (more than one serializer for a type). See [CustomSerializers.md](CustomSerializers.md).

## Async `SafeDataReader`

`SafeDataReader` now has async members: `ReadAsync`, `NextResultAsync`, `CloseAsync`, `IsDBNullAsync`, `GetFieldValueAsync<T>` (by ordinal or column name), null-safe getters such as `GetStringAsync`, `GetInt32Async`, `GetDateTimeAsync`, `GetSmartDateAsync`, and `DisposeAsync`:

```csharp
await using var dr = new SafeDataReader(await cm.ExecuteReaderAsync());
while (await dr.ReadAsync())
{
  var name = await dr.GetStringAsync("Name");
  var age = await dr.GetInt32Async("Age");
}
```

* `IsDbNullAsync` is obsolete: use `IsDBNullAsync`.
* `SafeSqlDataReader` inherits `ReadAsync`, `NextResultAsync` and `GetFieldValueAsync<T>` from `SafeDataReader` (same signatures). Recompile code built against CSLA 10. They no longer throw `NotSupportedException` when the wrapped reader isn't a `SqlDataReader`.

## `Microsoft.Data.SqlClient` 8 and Entra ID authentication

`Csla.Data.SqlClient` references `Microsoft.Data.SqlClient` 8.0.0 (CSLA 10: 5.2.2), so the app gets SqlClient 8 or later.

* **Entra ID (Azure AD) authentication moved to a separate package.** If any connection string uses an `Active Directory` authentication method (`Active Directory Default`, `Active Directory Managed Identity`, `Active Directory Interactive`, ...), add `Microsoft.Data.SqlClient.Extensions.Azure` **8.x** (it must match SqlClient 8). Without it the app builds, but opening the connection fails at run time. SQL Server and Windows integrated authentication don't need it.

  ```text
  dotnet add package Microsoft.Data.SqlClient.Extensions.Azure
  ```

  Make sure the resolved version is 8.x, matching the SqlClient major version.

* **`Azure.Identity` is no longer referenced** by `Csla.Data.SqlClient`. If your code uses `Azure.Identity` types directly, add your own `PackageReference`.
* **Changed defaults.** `MultiSubnetFailover` defaults to `true` for eligible TCP connections, and time spent waiting for a pooled connection now counts against the connection timeout. Set `MultiSubnetFailover=False` or raise `Connect Timeout` in the connection string if you relied on the old behavior.
* SQL Server 2005 connectivity and `Type System Version=SQL Server 2005` are removed.

## RabbitMQ channel declares durable queues

`Csla.Channels.RabbitMq` now declares the data portal queue and the named reply queue (`?reply=name`) as durable classic queues by default, so it works with RabbitMQ 4 (which denies transient non-exclusive queues). The default server-named reply queue stays exclusive. Messages are still non-persistent.

Choose the type with `RabbitMqPortalOptions.QueueType` (server) and `RabbitMqProxyOptions.ReplyQueueType` (client), using `Csla.Channels.RabbitMq.RabbitMqQueueType`:

| `RabbitMqQueueType` | Declares | Brokers |
|---|---|---|
| `Durable` (default) | Durable classic queue | RabbitMQ 3.x and 4.x |
| `Quorum` | Quorum queue (`x-queue-type: quorum`) | RabbitMQ 3.8 and later |
| `Transient` | Non-durable classic queue (CSLA 10 behavior) | RabbitMQ 3.x, or 4.x with `deprecated_features.permit.transient_nonexcl_queues = true` |

```csharp
// Server
services.AddCsla(o => o
  .DataPortal(o => o
    .AddServerSideDataPortal(o => o
      .UseRabbitMqPortal(o =>
      {
        o.DataPortalUri = new Uri("rabbitmq://host/queue");
        o.QueueType = RabbitMqQueueType.Durable;
      }))));

// Client with a named reply queue
services.AddCsla(o => o
  .DataPortal(o => o
    .AddClientSideDataPortal(o => o
      .UseRabbitMqProxy(o =>
      {
        o.DataPortalUrl = "rabbitmq://host/queue?reply=client1";
        o.ReplyQueueType = RabbitMqQueueType.Durable;
      }))));
```

What to check:

* **Existing transient queue on a 3.x broker.** RabbitMQ won't redeclare a queue with different settings: the server fails to start with `PRECONDITION_FAILED - inequivalent arg 'durable'` (AMQP code 406). Delete the queue once (transient queues also disappear when the broker restarts), or set `QueueType` (and `ReplyQueueType` for a named reply queue) to `Transient`. Every server listening on the same queue must use the same type.
* **URI port is honored.** `rabbitmq://host:5673/queue` now connects to port 5673 (CSLA 10 always used 5672). Remove ports that were wrong but ignored.
* **Credentials in the URI are percent-decoded**, and the password is everything after the first `:`. Encode reserved characters (`@` as `%40`), and write a literal `%` as `%25`.

## ASP.NET Core `CslaModelBinder` binds whole object graphs

In MVC and Razor Pages, `CslaModelBinder` (registered by `AddAspNetCore()`) now:

* binds editable child objects and child lists at any depth (`Children[0].GrandChildren[1].Name`);
* binds into the object passed to `TryUpdateModelAsync`, setting only posted values (CSLA 10 bound a separate object, so posted values never reached yours);
* honors `[BindNever]`, `[Bind]` and the `TryUpdateModelAsync` include list;
* waits for async business rules in the graph;
* no longer sets unposted child properties to `null`;
* binds a request that isn't a form post to a new object instead of throwing;
* **binds only properties with a public setter.** Properties with a `private`, `protected` or `init` setter, get-only properties and registered properties with no public property are no longer bound (CSLA 10 used `LoadProperty` for them);
* **doesn't store a value the setter rejects** (including a write authorization denial) or that can't be converted (`abc` for an `int`). It adds a ModelState error under the field name instead, so `ModelState.IsValid` and the `TryUpdateModelAsync` result are `false`. A conversion failure no longer throws;
* doesn't store a posted null in a not-null property of a non-`string` type.

Remove workarounds that copied posted values into a fetched object by hand.

**Keys with a private setter.** An `Id` with a `private` setter, posted back in a hidden field, now keeps its default value, so code that chooses insert vs. update from it, or saves with it, gets the wrong value. Take the key from the route, fetch (or create) the object, then bind the form into it:

```csharp
// Wrong (CSLA 11): Id has a private setter, so person.Id is 0 here
[HttpPost]
public async Task<IActionResult> Edit(PersonEdit person)
{
  person = await person.SaveAsync();
  return RedirectToAction(nameof(Index));
}

// Right: key from the route, bind into the fetched object
[HttpPost]
public async Task<IActionResult> Edit(int id, [FromServices] IDataPortal<PersonEdit> portal)
{
  var person = await portal.FetchAsync(id);
  if (!await TryUpdateModelAsync(person) || !ModelState.IsValid)
    return View(person);
  person = await person.SaveAsync();
  return RedirectToAction(nameof(Index));
}
```

This also stops a user from posting another object's key and saving over it. Check `ModelState.IsValid` (or the `TryUpdateModelAsync` result) before saving. See [AspNetCoreModelBinding.md](AspNetCoreModelBinding.md).

## `StateMode` is obsolete

Override the `SerializationInfo`-only overloads:

```csharp
// CSLA 10 (now CS0672/CS0618)
protected override void OnGetState(SerializationInfo info, StateMode mode) { /* ... */ }
protected override void OnSetState(SerializationInfo info, StateMode mode) { /* ... */ }

// CSLA 11
protected override void OnGetState(SerializationInfo info)
{
  base.OnGetState(info);
  info.AddValue("_custom", _custom);
}

protected override void OnSetState(SerializationInfo info)
{
  base.OnSetState(info);
  _custom = info.GetValue<string>("_custom");
}
```

Delete any `if (mode == StateMode.Undo)` branch: n-level undo takes snapshots through the serializer and never passes `StateMode.Undo`. Old overrides still run until you move them.

## CslaXml readers and writers removed

`CslaXmlReader`, `CslaXmlWriter`, `CslaXmlBinaryReader`, `CslaXmlBinaryWriter` and `CslaReaderWriterFactory.GetDataContractSerializer()` are removed. Delete configuration that selects them:

```csharp
// Remove
.UseMobileFormatter(m => m
  .MobileReader<CslaXmlBinaryReader>()
  .MobileWriter<CslaXmlBinaryWriter>())
```

The default `CslaBinaryReader`/`CslaBinaryWriter` use a different wire format, so update client and server together.

## View models

The Blazor, WPF, MAUI and Avalonia view models now share `Csla.Mvvm.ViewModel<T>` (in the `Csla` package). See [ViewModels.md](ViewModels.md). Breaking changes:

* **All:** `SaveAsync` returns `Task<T?>` (the saved model). An authorization rule that throws while `CanSave`, `CanEditObject` and the other status properties are calculated is captured in `Exception`/`ViewModelErrorText` and raises `Error`.
* **XAML (WPF, MAUI, Avalonia):** `SaveAsync` and `RefreshAsync` no longer throw. Check `Exception` and `ViewModelErrorText`, or handle `Error`, instead of `try`/`catch`. An invalid model isn't saved and only sets `ViewModelErrorText`:

  ```csharp
  // CSLA 10
  try { await vm.SaveAsync(); await NavigateBack(); }
  catch (Exception ex) { ShowError(ex); }

  // CSLA 11
  await vm.SaveAsync();
  if (vm.Exception is null && string.IsNullOrEmpty(vm.ViewModelErrorText))
    await NavigateBack();
  else
    ShowError(vm.ViewModelErrorText);
  ```

* **MAUI and Avalonia:** `ManageObjectLifetime` defaults to `true` (set `false` to keep CSLA 10 behavior); the public `ManageObjectLifetimeProperty` field is removed (use the `ManageObjectLifetime` property). On MAUI, `BeginAddNew` is obsolete: use `DoAddNew`.
* **XAML:** `RefreshAsync<F>(factory)` is obsolete; call `RefreshAsync(factory)`.
* **Blazor:** replace `protected override void OnModelChanged()` with `protected override void OnModelChanged(T? oldValue, T? newValue)` and call `base.OnModelChanged(oldValue, newValue)`.

## Other removals

* The CSLA `dotnet new` templates (`Support/Templates`) and the Visual Studio template installer are removed. Create projects with the standard .NET templates and add the `Csla` packages.

## Only if you use trimming or NativeAOT

CSLA 11 supports trimmed and NativeAOT apps. This section only applies if your app is published with `PublishTrimmed` or `PublishAot`, which includes Blazor WebAssembly (always trimmed) and .NET MAUI on iOS and Android (trimmed by default). Apps that aren't trimmed need no changes.

CSLA 11 marks APIs that can't work safely after trimming with `[RequiresUnreferencedCode]` or `[RequiresDynamicCode]`, so a trimmed app can show new `IL2026` or `IL3050` warnings where it calls them. To build a trimmed or NativeAOT app correctly, follow [TrimmingAndNativeAot.md](TrimmingAndNativeAot.md). It covers the business class requirements, which list types and APIs to avoid, serialization, generic data portal code, data portal servers, Blazor and MAUI.

## Analyzer changes

* CSLA0014 is now a warning (was info).
* CSLA0007 reports more getters and accepts `GetProperty(P)!` (see [above](#csla0007-reports-more-property-getters)).
* CSLA0010 no longer reports types with a declared custom serializer, including `ClaimsPrincipal`.
* New: CSLA0024 (partial), CSLA0025 (use generated extension method, also in `.razor`/`.cshtml` files and for classes in referenced assemblies; no code fix in Razor files), CSLA0026/CSLA0027 (`[CalculatedProperty]`), CSLA0028/CSLA0029 (serializer declarations), CSLA0030 (properties can't be generated), CSLA0031 (`[AddsToRuleContext]` usage), CSLA0032-CSLA0036 (not-null property mistakes; CSLA0032 and CSLA0036 are errors), CSLA0037/CSLA0038 (Info: migrate `PropertyInfo<T>` to `RegisterNotNullProperty`), CSLADP002-CSLADP011 (generator diagnostics; CSLADP002/CSLADP009 also cover a declared method that shares an operation with an inherited one).
* CSLA0017 accepts calls to helper methods marked `[AddsToRuleContext]` (namespace `Csla.Rules`). Replace CSLA0017 suppressions on rules that call such helpers with the attribute on the helper:

  ```csharp
  [AddsToRuleContext]
  public static void FailIf(this IRuleContext context, bool condition, string message)
  {
    if (condition)
      context.AddErrorResult(message);
  }
  ```
* New diagnostic suppressors CSLA1001-CSLA1004 hide `IDE0051`, `CA1822`, `IDE0060` and `IDE0058` false positives on data portal operations and CSLA configuration calls. Remove your own suppressions for those cases.
* The code fixes moved to `Csla.Analyzers.CodeFixes.dll` (in the `Csla` package). Only projects that reference `Csla.Analyzers.dll` directly by path need to add it.

See [Analyzers.md](Analyzers.md) for the full list.
