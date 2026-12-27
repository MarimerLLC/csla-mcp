# Upgrading from CSLA 10 to CSLA 11

This document applies to CSLA 11. It is a practical checklist for upgrading code written for CSLA 10 to CSLA 11, covering every breaking change with before and after code. If you are upgrading from a version earlier than CSLA 10, first apply the CSLA 10 upgrade guidance, then this one.

> This guide is in two parts. This part has the checklist and the project, data portal, property and collection changes. [Part 2](UpgradingToCsla11Part2.md) covers transactions, authorization, business rules, serialization, data access, RabbitMQ, ASP.NET Core and Blazor, view models, removals, trimming and analyzers.

## Upgrade checklist

1. Retarget to .NET 10 or .NET 11 (or keep .NET Framework 4.6.2-4.8 / `netstandard2.0`). [Details](#target-frameworks)
2. Update all `Csla*` package references to 11.x, and remove `Csla.Generator.AutoImplementProperties.CSharp` (build error `CSLABUILD001`). [Details](#retired-generator-package-cslabuild001)
3. Add an operation attribute to every `DataPortal_XYZ` / `Child_XYZ` method that lacks one (CSLA0014 code fix, plus a manual search for `...Async` names). **This is the most important step.** [Details](#attribute-only-data-portal-operations)
4. Declare business classes with operation methods `partial` (CSLA0024 code fix), including subclasses that declare operation methods of their own. [Details](#business-classes-should-be-partial-csla0024)
5. Nullable-enabled projects with `[CslaImplementProperties]`: non-nullable child object (and other non-`string` reference) properties are now not-null properties. Load each one in every `[Create]`/`[Fetch]`/`[CreateChild]`/`[FetchChild]`, declare it `T?`, or set `CslaGenerateNotNullProperties` to `false`. Fix CSLA0032-CSLA0036. Custom `IPropertyInfoFactory` and `IRuleContext` implementations need new members. [Details](#not-null-managed-properties)
6. Replace `new LazySingleton<T>()` with `new LazySingleton<T>(() => ...)`. [Details](#lazysingletont-parameterless-constructor-removed)
7. Move `AllowNew = false` / `AllowRemove = false` after loading list items, and stop adding or removing items while they are `false`. [Details](#allownew-and-allowremove-are-enforced)
8. Review code that reads `TransactionalAttribute` values, constructs `TransactionalDataPortal`, or changes `DataOptions` transaction defaults. [Details](UpgradingToCsla11Part2.md#transaction-changes)
9. If you use async per-type authorization rules, review `IsSavable` and save logic. [Details](UpgradingToCsla11Part2.md#issavable-and-async-authorization-rules)
10. Optional: adopt strongly typed data portal calls with `[DataPortalExtensions]`. [Details](UpgradingToCsla11Part2.md#optional-strongly-typed-data-portal-calls)
11. Only if the app is trimmed or compiled with NativeAOT: follow the trimming and NativeAOT guide. [Details](UpgradingToCsla11Part2.md#only-if-you-use-trimming-or-nativeaot)
12. If a Blazor app uses state management (`UseInMemoryApplicationContextManager = false`), check `SessionExpiration`: sessions idle for 1 hour are now purged automatically. [Details](UpgradingToCsla11Part2.md#blazor-sessions-are-purged-automatically)
13. Check rules that depend on `CheckRules()` order or rerun behavior: priority now applies across all properties, and reruns only follow output values. `UseLegacyCheckRules()` restores CSLA 10 behavior temporarily. [Details](UpgradingToCsla11Part2.md#checkrules-runs-rules-as-a-batch)
14. Add `IsSequential` to custom `IBusinessRuleBase` implementations that don't inherit `BusinessRuleBase`. Optionally set `IsSequential = true` on async rules that later rules depend on. [Details](UpgradingToCsla11Part2.md#sequential-async-rules)
15. Review handlers for `PropertyChanged`, `ValidationComplete` and `BusyChanged`, code after `await WaitForIdle()`, and custom `IHostRules` implementations (add `PropertyIdle`). [Details](UpgradingToCsla11Part2.md#async-rule-completion-reports-idle-last)
16. Replace `MarkClean()`/`MarkOld()` calls that undo dirtiness from rule-calculated values with `[CalculatedProperty]`; add `IsCalculated` to custom `IPropertyInfo` implementations; check `[DoNotSerialize]` properties that hold objects. [Details](UpgradingToCsla11Part2.md#calculated-properties-and-donotserialize)
17. Pass a factory to `LazyGetPropertyAsync` / `LazyReadPropertyAsync` instead of a `Task<P>` (CS0618), and drop the loaded/loading guard. [Details](UpgradingToCsla11Part2.md#lazygetpropertyasync-and-lazyreadpropertyasync-take-a-factory)
18. Fix new CSLA0007 warnings on getters like `=> GetProperty(P).ToUpper()`, and remove CSLA0007 suppressions on `GetProperty(P)!` getters. [Details](UpgradingToCsla11Part2.md#csla0007-reports-more-property-getters)
19. Optional: declare `MobileFormatter` custom serializers with attributes so CSLA0010 stops reporting their types. [Details](UpgradingToCsla11Part2.md#custom-serializers-can-be-declared-with-attributes)
20. Replace `IsDbNullAsync` with `IsDBNullAsync`, and recompile code that uses `SafeSqlDataReader`. [Details](UpgradingToCsla11Part2.md#async-safedatareader)
21. `Csla.Data.SqlClient` (SqlClient 8): add `Microsoft.Data.SqlClient.Extensions.Azure` 8.x for `Active Directory` (Entra ID) connection strings, reference `Azure.Identity` yourself if you use it, and review `MultiSubnetFailover` and connection timeouts. [Details](UpgradingToCsla11Part2.md#microsoftdatasqlclient-8-and-entra-id-authentication)
22. `Csla.Channels.RabbitMq`: queues are durable by default. On a RabbitMQ 3.x broker, delete the old transient queue or set `QueueType`/`ReplyQueueType` to `Transient`; check URI ports and percent-encode credentials. [Details](UpgradingToCsla11Part2.md#rabbitmq-channel-declares-durable-queues)
23. ASP.NET Core MVC / Razor Pages: check controller code that relies on the old `CslaModelBinder` behavior. Only public setters are bound: take keys with a `private` setter from the route, not a hidden field. Check `ModelState.IsValid` / the `TryUpdateModelAsync` result for rejected values. [Details](UpgradingToCsla11Part2.md#aspnet-core-cslamodelbinder-binds-whole-object-graphs)
24. Move `OnGetState`/`OnSetState` overrides that take a `StateMode` to the `SerializationInfo`-only overloads. [Details](UpgradingToCsla11Part2.md#statemode-is-obsolete)
25. Remove `MobileReader<T>()` / `MobileWriter<T>()` configuration that names the removed `CslaXml*` readers and writers. [Details](UpgradingToCsla11Part2.md#cslaxml-readers-and-writers-removed)
26. View models: XAML `SaveAsync`/`RefreshAsync` no longer throw; Blazor `OnModelChanged()` overrides take `(T? oldValue, T? newValue)`; `ManageObjectLifetime` defaults to `true` on MAUI and Avalonia. [Details](UpgradingToCsla11Part2.md#view-models)
27. Stop using the CSLA `dotnet new` templates and the Visual Studio template installer; they are removed. [Details](UpgradingToCsla11Part2.md#other-removals)
28. Projects that reference `Csla.Analyzers.dll` directly by path: add `Csla.Analyzers.CodeFixes.dll`. [Details](UpgradingToCsla11Part2.md#analyzer-changes)
29. Optional: migrate hand-written `PropertyInfo<T>` registrations to `RegisterNotNullProperty` with the CSLA0037 (Fix All) and CSLA0038 (one at a time) code fixes, and mark rule helper methods that call `IRuleContext.Add...()` with `[AddsToRuleContext]` instead of suppressing CSLA0017. [Details](UpgradingToCsla11Part2.md#analyzer-changes)

## Target frameworks

CSLA 11 targets .NET 10 and .NET 11. It no longer targets .NET 8 or .NET 9. The `netstandard2.0` and .NET Framework 4.6.2, 4.7.2 and 4.8 targets are unchanged.

| Package | CSLA 11 targets |
|---|---|
| `Csla` | `netstandard2.0`, `net462`, `net472`, `net48`, `net10.0`, `net11.0` |
| `Csla.AspNetCore`, `Csla.Blazor`, ... | `net10.0`, `net11.0` |
| `Csla.Maui` | `net10.0-*` and `net11.0-*` (android, ios, maccatalyst, windows) |

Before:

```xml
<PropertyGroup>
  <TargetFramework>net8.0</TargetFramework>
</PropertyGroup>
<ItemGroup>
  <PackageReference Include="Csla" Version="10.2.0" />
</ItemGroup>
```

After:

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
</PropertyGroup>
<ItemGroup>
  <PackageReference Include="Csla" Version="11.0.0" />
</ItemGroup>
```

On .NET 11, Android apps that use `Csla.Maui` need Android API level 24 or later (a .NET 11 for Android requirement). The `net10.0-android` target still supports API level 21.

## Retired generator package (CSLABUILD001)

The source generators that were in `Csla.Generator.AutoImplementProperties.CSharp` are now bundled in the `Csla` package and run automatically in every C# project that references `Csla`. The separate package is retired. While a project still references it, the build fails with:

```text
error CSLABUILD001: The Csla.Generator.AutoImplementProperties.CSharp package is retired. Starting with CSLA 11 its source generators are included in the Csla package. Remove the PackageReference to Csla.Generator.AutoImplementProperties.CSharp (and any matching PackageVersion entry).
```

Before:

```xml
<ItemGroup>
  <PackageReference Include="Csla" Version="10.2.0" />
  <PackageReference Include="Csla.Generator.AutoImplementProperties.CSharp" Version="10.2.0" />
</ItemGroup>
```

After:

```xml
<ItemGroup>
  <PackageReference Include="Csla" Version="11.0.0" />
</ItemGroup>
```

With central package management, also remove the `<PackageVersion Include="Csla.Generator.AutoImplementProperties.CSharp" ... />` line from `Directory.Packages.props`.

No code changes are needed: `[CslaImplementProperties]`, `[CslaImplementPropertiesInterface<T>]` and `[CslaIgnoreProperty]` are now in `Csla.dll`, still in the `Csla` namespace.

## Attribute-only data portal operations

In CSLA 10, if the data portal couldn't find a method with an operation attribute, it fell back to finding a method by name (`DataPortal_Fetch`, `Child_Update`, ...), controlled by `DataPortalOptions.UseLegacyOperationMethods`. **CSLA 11 removes this fallback.** The data portal only calls methods that have an operation attribute, and the `UseLegacyOperationMethods` option is gone (delete any code that sets it).

### Legacy name to attribute mapping

| Legacy method name | Attribute to add |
|---|---|
| `DataPortal_Create` | `[Create]` |
| `DataPortal_Fetch` | `[Fetch]` |
| `DataPortal_Insert` | `[Insert]` |
| `DataPortal_Update` | `[Update]` |
| `DataPortal_Delete` | `[Delete]` |
| `DataPortal_DeleteSelf` | `[DeleteSelf]` |
| `DataPortal_Execute` | `[Execute]` |
| `Child_Create` | `[CreateChild]` |
| `Child_Fetch` | `[FetchChild]` |
| `Child_Insert` | `[InsertChild]` |
| `Child_Update` | `[UpdateChild]` |
| `Child_DeleteSelf` | `[DeleteSelfChild]` |
| `Child_Execute` | `[ExecuteChild]` |

The same mapping applies to the `Async` forms of these names (for example `DataPortal_FetchAsync` needs `[Fetch]`, `Child_UpdateAsync` needs `[UpdateChild]`).

Before (CSLA 10, found by name):

```csharp
public class Customer : BusinessBase<Customer>
{
  private void DataPortal_Fetch(int id)
  {
    // ...
  }

  private void DataPortal_Insert()
  {
    // ...
  }
}
```

After (CSLA 11):

```csharp
public partial class Customer : BusinessBase<Customer>
{
  [Fetch]
  private void DataPortal_Fetch(int id)
  {
    // ...
  }

  [Insert]
  private void DataPortal_Insert()
  {
    // ...
  }
}
```

Once a method has an attribute its name no longer matters, so you can rename it (for example to `Fetch` and `Insert`).

### Finding affected methods (CSLA0014)

Analyzer **CSLA0014** reports methods in CSLA types that have a legacy operation name but no operation attribute. In CSLA 11 it is a **warning** (it was informational in CSLA 10), and its code fix adds the correct attribute. Run the code fix with "Fix all occurrences in Solution".

CSLA0014 matches the exact legacy names only (`DataPortal_Fetch`, `Child_Update`, ...). It does **not** report the `Async` forms such as `DataPortal_FetchAsync` or `Child_UpdateAsync`. Search for those yourself, for example with the regex `(DataPortal|Child)_\w+Async\s*\(` and add the attribute by hand.

A method that overrides a base class method inherits the base method's attribute, so it does not need its own (and CSLA0014 doesn't report it).

### Pitfall: silently skipped methods

A legacy-named method without an attribute is never called. Usually the data portal then throws at runtime because no matching operation exists. But **when a CSLA base class has its own operation method, the base method runs instead and your method is silently skipped**:

**Child create.** `BusinessBase`, `BusinessListBase` and `BusinessBindingListBase` have a `protected virtual void Child_Create()` that is now marked `[CreateChild]`. A child class with its own attribute-less `Child_Create()` gets the base version, which only checks business rules, so your default values are never set:

```csharp
// CSLA 10: called by name. CSLA 11: NEVER called; BusinessBase.Child_Create() runs instead.
private async Task Child_Create()
{
  LoadProperty(QuantityProperty, 1);
  await BusinessRules.CheckRulesAsync();
}

// CSLA 11: add the attribute (or override the base method instead)
[CreateChild]
private async Task Child_Create()
{
  LoadProperty(QuantityProperty, 1);
  await BusinessRules.CheckRulesAsync();
}

// Also correct: an override inherits [CreateChild] from the base method
protected override void Child_Create()
{
  LoadProperty(QuantityProperty, 1);
  base.Child_Create();   // calls CheckRules(), which doesn't wait for async rules
}
```

The base `Child_Create()` is still called when you create a child with no criteria and the class has no better matching `[CreateChild]` method, so a child with no create method of its own still gets its rules checked.

**Child list update.** A list that overrides the synchronous `Child_Update(params object[])` without `[UpdateChild]` is skipped. The data portal calls the base `Child_UpdateAsync` (which is marked `[UpdateChild]`) and updates the child items, but nothing else your override did:

```csharp
// CSLA 11: this override is NOT called by the data portal
protected override void Child_Update(params object[] parameters)
{
  WriteAuditRecord();
  base.Child_Update(parameters);
}

// Fix 1: mark the override
[UpdateChild]
protected override void Child_Update(params object[] parameters)
{
  WriteAuditRecord();
  base.Child_Update(parameters);
}

// Fix 2: override the async method instead (it inherits [UpdateChild])
protected override async Task Child_UpdateAsync(params object[] parameters)
{
  WriteAuditRecord();
  await base.Child_UpdateAsync(parameters);
}
```

### Sync Child_Update helper

The synchronous `Child_Update(params object[])` helper on `BusinessListBase`, `BusinessBindingListBase` and `BusinessDocumentBase` has no operation attribute. You can still call it from your own synchronous `[Update]`, `[Insert]` or `[DeleteSelf]` methods of a root list:

```csharp
[Update]
private void Update()
{
  Child_Update();   // still fine: a normal method call
}
```

The data portal itself calls `Child_UpdateAsync` (marked `[UpdateChild]`) when it updates a child list.

### Other base class changes

* **"Not supported" operations removed.** `CommandBase`, `ReadOnlyBase`, `ReadOnlyListBase`, `ReadOnlyBindingListBase`, `NameValueListBase`, `DynamicListBase` and `DynamicBindingListBase` no longer have private `DataPortal_XYZ` methods that threw `NotSupportedException` (for example when updating a read-only object). Those calls now fail with the data portal's normal "method not found" error. Code that caught `NotSupportedException` for these cases must handle the data portal exception instead.
* **ObjectFactory child create.** Creating a child of a type that uses `[ObjectFactory]` no longer looks for a method named `Child_Create` on the factory or the business class. The data portal calls the business class's `[CreateChild]` method (or the base class default described above).

## Business classes should be partial (CSLA0024)

The `Csla` package now includes a source generator that lets the data portal call operation methods directly instead of through reflection. It can only do that for classes that are `partial`, along with every containing type. This is not a compile-time break: non-partial classes still work through reflection. But analyzer **CSLA0024** (warning) reports them, and its code fix adds `partial`.

Before:

```csharp
[CslaImplementProperties]
public partial class CustomerEdit : BusinessBase<CustomerEdit> { /* already partial */ }

public class OrderEdit : BusinessBase<OrderEdit>
{
  [Fetch]
  private void Fetch(int id) { }
}
```

After:

```csharp
public partial class OrderEdit : BusinessBase<OrderEdit>
{
  [Fetch]
  private void Fetch(int id) { }
}
```

Benefits: no reflection on the server, private operation methods are no longer flagged as unused by IDEs, and the trimmer keeps them. Also watch for **CSLADP002** / **CSLADP009**, which report operation methods that map to the same operation name, including a method you declare that shares an operation with one inherited from a base class (reported at the declared method). See [DataPortalOperationDispatch.md](DataPortalOperationDispatch.md).

Base classes and subclasses:

* Operation methods can stay on a shared (`partial`) base class. The generated code of each concrete class also calls the operation methods it inherits (non-private ones, overrides called virtually, CSLA's own `Child_Create`/`Child_UpdateAsync`), so no reflection is needed for them.
* A subclass that declares no operation methods (or only `override`s of base operation methods) is dispatched by its base class's generated code, `partial` or not.
* **A subclass that declares operation methods of its own must be `partial` too** (CSLA0024 reports it). If it isn't, all of its data portal calls go through reflection, because the base class's generated code doesn't know its methods (for example a `new Fetch(int)` that hides the base `Fetch(int)`).

## Not-null managed properties

CSLA 11 adds not-null properties: a `NotNullPropertyInfo<T>` registered with `RegisterNotNullProperty`, whose typed `GetProperty`/`ReadProperty` return `T` (no `!`). Null writes are rejected, and the data portal checks the property when it completes an object. Hand-written `RegisterProperty` code keeps working unchanged. See [NullableProperties.md](NullableProperties.md) for how to declare properties.

### Generated properties change

In a project with nullable annotations enabled, `[CslaImplementProperties]` and `[CslaImplementPropertiesInterface<T>]` now register every non-nullable property with `RegisterNotNullProperty`:

* `string`: gets the `string.Empty` default. No change needed.
* Value types: never null. No change needed.
* **Any other non-nullable reference type (typically a child object or child list): must be loaded in every `[Create]`, `[Fetch]`, `[CreateChild]` and `[FetchChild]` (and `[Execute]` for a command), or the data portal throws `InvalidOperationException`.** CSLA0033 (warning) points out operations that don't load it.
* Properties declared `T?`, with `[AllowNull]`/`[MaybeNull]`, or of an unconstrained generic type keep `RegisterProperty`.

Before (CSLA 10: `LineItems` was simply null after this `Create`):

```csharp
[CslaImplementProperties]
public partial class Order : BusinessBase<Order>
{
  public partial int Id { get; private set; }
  public partial LineItemList LineItems { get; private set; }

  [Create]
  private async Task Create()   // CSLA 11: CSLA0033, and the data portal throws at the end of Create
  {
    await BusinessRules.CheckRulesAsync();
  }
}
```

After, pick one per property:

```csharp
// 1. Load it on every path (recommended for a child that always exists)
[Create]
private async Task Create([Inject] IChildDataPortal<LineItemList> itemsPortal)
{
  LoadProperty(LineItemsProperty, await itemsPortal.CreateChildAsync());
  await BusinessRules.CheckRulesAsync();
}

// 2. Or declare it nullable when it can legitimately be absent (keeps RegisterProperty)
public partial LineItemList? LineItems { get; private set; }
```

```xml
<!-- 3. Or restore the CSLA 10 output for every generated property in the project -->
<PropertyGroup>
  <CslaGenerateNotNullProperties>false</CslaGenerateNotNullProperties>
</PropertyGroup>
```

New build errors on generated properties:

* **CSLA0036**: a generated property (value types included) used with `LazyGetProperty`, `LazyGetPropertyAsync`, `LazyReadProperty`, `LazyReadPropertyAsync` or `LoadPropertyAsync`. Declare it `T?`.
* **CSLA0032**: a generated non-`string` reference property with `[DoNotSerialize]` or `[CalculatedProperty]`. Declare it `T?` (at run time the type otherwise throws `InvalidOperationException` as soon as an instance's properties are used).

### New runtime behavior to handle

| Situation | Result |
|---|---|
| Null written to a not-null non-`string` property (`SetProperty`, `LoadProperty`, untyped and `*Convert` forms, `RuleContext.AddOutValue(value)`) | `ArgumentNullException` |
| `AddOutValue(property, null)` | Substitutes the property's default value; throws only when there is none (`string` becomes `string.Empty`) |
| A rule outputs null for a not-null non-`string` property | Value not stored; the rule gets an Error result |
| A not-null property without a default is still null at the end of Create, Fetch, Execute or Update, or at the start of Update (root or child) | `InvalidOperationException` naming the type and properties; callers of `IDataPortal<T>` get a `DataPortalException`, read its `BusinessException` |
| Delayed-load methods on a not-null property | `NotSupportedException` |
| Null written to a not-null `string` | Stored as `string.Empty`, never throws |
| Broken static property registration (for example registered twice) | Now fails in the data portal's Create/Fetch, even if the operation touches no property |

What to check:

* **Hand-written `string`.** `RegisterNotNullProperty<string>(nameof(Name))` has **no** default: it reads null until loaded and must be loaded like a child object. Register it with `RegisterNotNullProperty<string>(nameof(Name), null, string.Empty)`. Passing `""` as the second argument is the friendly name, not a default (CSLA0035).
* **Several fetch shapes.** A type whose fetch operations don't all load a not-null property: load it anyway, declare it `T?`, or split the type.
* **Read authorization rules.** A denied read returns the default value, null without one: give the property a default or declare it `T?` (CSLA0034).
* **Commands.** A command's `[Create]` isn't checked, and inputs of a command sent with `ExecuteAsync(command)` aren't checked before `[Execute]`. Pass required inputs as criteria or declare them `T?`.
* **Transactions.** In `Manual` mode (the default), a root object's failed check at the end of Update or Execute is reported after your own commit. With `TransactionScope` it rolls back.
* **Object factories.** The root object an `ObjectFactory` returns is checked. Children and list items the factory builds by hand (without the child data portal) are only checked if the factory calls the protected `VerifyNotNullInvariant(obj)` on each one. `NotNullInvariant.GetUnsatisfiedProperties(obj)` and `NotNullInvariant.Verify(obj)` check any object.
* **Model binding.** `CslaModelBinder` (ASP.NET Core and MVC 5) doesn't store a posted null in a not-null non-`string` property; it keeps its value (or stays unloaded). Validate such input with a business rule.
* **Custom `IPropertyInfoFactory`.** Implement the three new members:

  ```csharp
  public NotNullPropertyInfo<T> CreateNotNull<T>(Type containingType, string name) where T : notnull
    => CreateNotNull<T>(containingType, name, friendlyName: null);

  public NotNullPropertyInfo<T> CreateNotNull<T>(Type containingType, string name, string? friendlyName) where T : notnull
    => new NotNullPropertyInfo<T>(name, friendlyName, containingType);

  public NotNullPropertyInfo<T> CreateNotNull<T>(Type containingType, string name, string? friendlyName, T defaultValue) where T : notnull
    => new NotNullPropertyInfo<T>(name, friendlyName, containingType, defaultValue);
  ```

* **Custom `IRuleContext` (for example hand-written test doubles).** Add `T GetInputValue<T>(NotNullPropertyInfo<T>)`, `bool TryGetInputValue<T>(NotNullPropertyInfo<T>, [MaybeNullWhen(false)] out T value)` and `void AddOutValue<T>(NotNullPropertyInfo<T>, T value)`, each `where T : notnull`. `RuleContext` already has them.
* **Rule code.** `AddOutValue` with a not-null property now binds to the typed overload, so passing a maybe-null value (such as a `string?`) gives a nullable warning (an error with `WarningsAsErrors=nullable`):

  ```csharp
  // Warning: name is string?
  context.AddOutValue(NameProperty, name);

  // Fix: pass a non-null value, or cast to IPropertyInfo to keep the untyped member
  context.AddOutValue(NameProperty, name ?? string.Empty);
  context.AddOutValue((IPropertyInfo)NameProperty, name);
  ```

  See [BusinessRules.md](BusinessRules.md#rules-with-not-null-properties).

Analyzers that help: CSLA0032-CSLA0036 report not-null mistakes at build time. CSLA0037 (Info, Fix All) migrates value-type, `string` and defaulted `PropertyInfo<T>` registrations with no new load paths; CSLA0038 (Info, no Fix All) migrates child objects one at a time after you check their load paths. See [Analyzers.md](Analyzers.md#not-null-property-diagnostics-csla0032---csla0038).

## LazySingleton<T> parameterless constructor removed

The parameterless constructor of `Csla.LazySingleton<T>` is removed because it never worked: reading `Value` threw `NullReferenceException`, and DI creation failed. `LazySingleton<T>` also no longer implements `IUseApplicationContext`. The only constructor is `LazySingleton(Func<T>)`.

Before:

```csharp
var lazy = new LazySingleton<Dictionary<string, object>>();
```

After:

```csharp
var lazy = new LazySingleton<Dictionary<string, object>>(() => new Dictionary<string, object>());
```

If the value needs DI services, create it in the delegate, for example `new LazySingleton<MyType>(() => (MyType)applicationContext.CreateInstanceDI(typeof(MyType)))`. Or use `System.Lazy<T>`, which covers the same use case.

## AllowNew and AllowRemove are enforced

`BusinessListBase`, `BusinessBindingListBase`, `DynamicListBase` and `DynamicBindingListBase` now enforce their `AllowNew` and `AllowRemove` properties. Previously these only informed data binding.

* `AllowNew == false`: `AddNew`, `AddNewAsync`, `Add`, `AddRange` and `Insert` throw `NotSupportedException`.
* `AllowRemove == false`: `Remove`, `RemoveAt`, `Clear` and `RemoveItemAsync` throw `NotSupportedException`. For `DynamicBindingListBase` the exception is thrown before the item is deleted from the database.
* Replacing an item through the indexer (`list[i] = item`) is still allowed.
* N-level undo, deserialization and graph merging still add and remove items as needed.
* `AllowRemove` now defaults to `true` for `BusinessListBase` and `DynamicListBase` (as it already did for the binding list types).
* `AllowNew` now keeps its value when the data portal returns the list. In CSLA 10 it was reset to `true` when the list's `ApplicationContext` was set, so setting it in a fetch method had no lasting effect.

The setters are `protected`, so these properties are set inside the list class. If your fetch code sets them to `false` before loading items, it now throws. Move the assignment after the items are loaded.

Before (works in CSLA 10, throws in CSLA 11):

```csharp
[Fetch]
private void Fetch([Inject] IChildDataPortal<LineItem> childPortal, [Inject] ILineItemDal dal)
{
  AllowNew = false;
  AllowRemove = false;
  using (LoadListMode)
  {
    foreach (var data in dal.Fetch())
      Add(childPortal.FetchChild(data));   // NotSupportedException
  }
}
```

After:

```csharp
[Fetch]
private void Fetch([Inject] IChildDataPortal<LineItem> childPortal, [Inject] ILineItemDal dal)
{
  using (LoadListMode)
  {
    foreach (var data in dal.Fetch())
      Add(childPortal.FetchChild(data));
  }
  AllowNew = false;
  AllowRemove = false;
}
```

Also check UI and business code that adds or removes items on such lists (for example a "Delete row" button bound to a read-only grid): it now gets an exception instead of silently succeeding.

