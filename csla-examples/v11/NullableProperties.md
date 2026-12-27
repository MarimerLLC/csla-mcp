# Nullable Reference Types and CSLA Properties

With nullable reference types enabled (`<Nullable>enable</Nullable>`), a hand-written CSLA property registered with `RegisterProperty` whose type is a non-nullable reference type gets **CS8603** ("Possible null reference return") in its getter. This is common when upgrading from CSLA 9 or 10.

```csharp
public static readonly PropertyInfo<string> NameProperty = RegisterProperty<string>(nameof(Name));
public string Name
{
    get => GetProperty(NameProperty); // CS8603
    set => SetProperty(NameProperty, value);
}
```

In CSLA 11, declare a property that is never null as a **not-null property**: register it with `RegisterNotNullProperty` and store it in a `NotNullPropertyInfo<T>` field (namespace `Csla`). Its typed `GetProperty` and `ReadProperty` return `T` instead of `T?`, so the getter needs no `!`. In exchange, CSLA enforces the value: it rejects null writes, and the data portal checks the property when it completes an object.

```csharp
public static readonly NotNullPropertyInfo<string> NameProperty =
    RegisterNotNullProperty<string>(nameof(Name), null, string.Empty);
public string Name
{
    get => GetProperty(NameProperty);   // returns string, no CS8603, no !
    set => SetProperty(NameProperty, value);
}
```

Don't wrap getters in `#pragma warning disable CS8603`. Decide for each property whether it can actually be null.

## Decision Rules

| Situation | Registration | Property type and getter |
| --------- | ------------ | ------------------------ |
| `string` | `RegisterNotNullProperty<string>(nameof(X), null, string.Empty)` | `string`, `GetProperty(XProperty)` |
| Value type (`int`, `DateTime`, enum...) | `RegisterNotNullProperty<int>(nameof(X))` | `int`, `GetProperty(XProperty)` |
| Child object or list loaded in every `[Create]`/`[Fetch]`/`[CreateChild]`/`[FetchChild]` | `RegisterNotNullProperty<OrderItemList>(nameof(X))` | `OrderItemList`, `GetProperty(XProperty)` |
| Value can legitimately be absent | `RegisterProperty<Address>(nameof(X))` | `Address?`, `GetProperty(XProperty)` |
| Non-`string` reference type with a read authorization rule and no natural default | `RegisterProperty<CreditSummary>(nameof(X))` | `CreditSummary?` |
| Not serialized (`[DoNotSerialize]`, `[CalculatedProperty]`) non-`string` reference type | not-null **with a default value**, or `RegisterProperty` | `T`, or `T?` |
| Async lazy load (`LazyGetPropertyAsync`, `LazyReadPropertyAsync`) | `RegisterProperty<T>(nameof(X), RelationshipTypes.LazyLoad)` | `T?` |
| Sync lazy load whose generator always returns an object | `RegisterProperty<T>(nameof(X), RelationshipTypes.LazyLoad)` | `T`, `LazyGetProperty(XProperty, ...)!` |
| Only some fetch shapes of the type load it | `RegisterProperty<T>(nameof(X))` | `T?` |
| Code that must also build with CSLA 10 | `RegisterProperty<T>(nameof(X))` | `T`, `GetProperty(XProperty)!` |

**Keep the `PropertyInfo<T>` type argument non-nullable**, even when the property is nullable. Use `PropertyInfo<CreditSummary>` with a `CreditSummary?` property, not `PropertyInfo<CreditSummary?>`. With `PropertyInfo<ShipmentInfo?>`, a factory that returns `Task<ShipmentInfo>` (such as `FetchChildAsync`) doesn't match the `Func<Task<ShipmentInfo?>>` that `LazyGetPropertyAsync` expects, and produces a nullability warning.

## Not-Null Properties

```csharp
[Serializable]
public partial class OrderEdit : BusinessBase<OrderEdit>
{
    public static readonly NotNullPropertyInfo<int> IdProperty = RegisterNotNullProperty<int>(nameof(Id));
    public int Id
    {
        get => GetProperty(IdProperty);
        private set => LoadProperty(IdProperty, value);
    }

    public static readonly NotNullPropertyInfo<string> CustomerNameProperty =
        RegisterNotNullProperty<string>(nameof(CustomerName), "Customer name", string.Empty);
    public string CustomerName
    {
        get => GetProperty(CustomerNameProperty);
        set => SetProperty(CustomerNameProperty, value);
    }

    // No default value: every Create/Fetch must load it
    public static readonly NotNullPropertyInfo<OrderItemList> ItemsProperty =
        RegisterNotNullProperty<OrderItemList>(nameof(Items));
    public OrderItemList Items
    {
        get => GetProperty(ItemsProperty);
        private set => LoadProperty(ItemsProperty, value);
    }

    [Create]
    private async Task Create([Inject] IChildDataPortal<OrderItemList> itemsPortal)
    {
        LoadProperty(ItemsProperty, await itemsPortal.CreateChildAsync());
        await BusinessRules.CheckRulesAsync();
    }

    [Fetch]
    private async Task Fetch(int id, [Inject] IOrderDal dal, [Inject] IChildDataPortal<OrderItemList> itemsPortal)
    {
        var data = await dal.GetAsync(id);
        LoadProperty(IdProperty, data.Id);
        LoadProperty(CustomerNameProperty, data.CustomerName);
        LoadProperty(ItemsProperty, await itemsPortal.FetchChildAsync(data.Id));
        await BusinessRules.CheckRulesAsync();
    }
}
```

`RegisterNotNullProperty<P>` (`where P : notnull`) has the same forms as `RegisterProperty`, on `BusinessBase` (and so `BusinessDocumentBase`), `ReadOnlyBase`, `CommandBase` and `ManagedObjectBase`:

* `RegisterNotNullProperty<P>(string propertyName)` and `RegisterNotNullProperty<P>(x => x.Name)`
* `RegisterNotNullProperty<P>(propertyName, string? friendlyName)` (and the lambda form)
* `RegisterNotNullProperty<P>(propertyName, string? friendlyName, P defaultValue)` (and the lambda form)
* `RegisterNotNullProperty<P>(NotNullPropertyInfo<P> info)` for an info you create yourself

Rules:

* **Give every `string` the default `string.Empty`.** A hand-written `RegisterNotNullProperty<string>(nameof(Name))` has a null default, not `string.Empty`: it reads null until loaded and fails the data portal check if an operation doesn't load it. The source generator and the CSLA0037 code fix add the `string.Empty` default for you.
* **A property with a default value** is satisfied by that default until something else is loaded. Don't use a mutable object as a default value; every instance shares it.
* **A property without a default value** (child objects, lists, `byte[]`, `List<T>`...) must be loaded by every operation that completes the object, see [The Data Portal Check](#the-data-portal-check).
* **A value type** is never null, so it always satisfies the check.
* A not-null property can't be lazy loaded and can't use a private backing field. Use `PropertyInfo<T>` for those.

```csharp
// Wrong: no default, so Name is null until loaded and fails the data portal check
public static readonly NotNullPropertyInfo<string> NameProperty = RegisterNotNullProperty<string>(nameof(Name));

// Wrong: "" is the friendly name, not the default value (CSLA0035)
public static readonly NotNullPropertyInfo<string> NameProperty = RegisterNotNullProperty<string>(nameof(Name), "");

// Right
public static readonly NotNullPropertyInfo<string> NameProperty =
    RegisterNotNullProperty<string>(nameof(Name), null, string.Empty);
```

### Writing Null

* **`string`** stores null as `string.Empty` on every write path (`SetProperty`, `LoadProperty`, their untyped and `*Convert` forms, business rule output). Its setter never throws. `AddOutValue(property, null)` first substitutes the property's default value, so only a value that is still null becomes `string.Empty`.
* **Any other reference type** rejects null: `SetProperty`, `LoadProperty` and their untyped and `*Convert` forms throw `ArgumentNullException`, and nothing is stored. In a rule, `RuleContext.AddOutValue(value)` throws for null; `AddOutValue(property, null)` substitutes the default value first and throws only when there is none. A rule whose output is still null gets an Error result.
* The typed `SetProperty`/`LoadProperty` take a `P`, so passing a value that may be null gives a nullable warning at build time.
* Bind a UI control that can produce null (a clearable lookup) to a nullable `T?` property, not to a not-null non-`string` property: its setter throws during binding.

### The Data Portal Check

At the **end of Create, Fetch, Execute and Update**, and at the **start of Update**, the data portal throws `InvalidOperationException` for an object, root or child, whose not-null property without a default value is null. The message names the type and every failing property.

* Callers of `IDataPortal<T>` get it wrapped in a `DataPortalException`: catch that and read `BusinessException` (or `InnerException`).
* Root objects are checked, and so are child objects that go through the child data portal (`CreateChild`, `FetchChild`, `UpdateChild`). A child that isn't dirty isn't saved, so it isn't checked. Each check covers one object and doesn't look into its children.
* **Load child objects held in not-null properties in every `[Create]`, `[Fetch]`, `[CreateChild]` and `[FetchChild]`.** Create an empty child list in `[Create]` with an injected `IChildDataPortal<T>` (example above).
* A `BusinessBase` child with such properties needs its own `[CreateChild]` that loads them. The inherited `Child_Create()` loads nothing.
* Commands: `[Create]` isn't checked, and the inputs of a command sent with `ExecuteAsync(command)` aren't checked before `[Execute]`. A property still null when `[Execute]` returns fails. See `Command.md`.
* If one type has several fetch shapes and some don't load the property, load it anyway, declare it nullable, or split the type.
* Transactions: with `[Transactional(TransactionalTypes.TransactionScope)]` the root's check runs inside the transaction, so a failure rolls back. In `Manual` mode (the default) the root's end-of-operation check runs after your code has committed. A child's failure is raised while your root code runs, before it commits.

Analyzer **CSLA0033** warns at build time about an operation that doesn't visibly load such a property, and about a `BusinessBase` child without its own `[CreateChild]`.

```csharp
// Wrong: Create doesn't load Items; CSLA0033 at build time,
// InvalidOperationException (in a DataPortalException) at run time
[Create]
private async Task Create()
{
    await BusinessRules.CheckRulesAsync();
}

// Right
[Create]
private async Task Create([Inject] IChildDataPortal<OrderItemList> itemsPortal)
{
    LoadProperty(ItemsProperty, await itemsPortal.CreateChildAsync());
    await BusinessRules.CheckRulesAsync();
}
```

### Delayed Loading Isn't Supported

`LazyGetProperty`, `LazyGetPropertyAsync`, `LazyReadProperty`, `LazyReadPropertyAsync` and `LoadPropertyAsync` throw `NotSupportedException` for a not-null property, and analyzer **CSLA0036** reports it at build time. Register a lazy-loaded property with `RegisterProperty` (see [Lazy-Loaded Children](#lazy-loaded-children)).

### Read Authorization Rules

When a read authorization rule denies access, `GetProperty` returns the property's default value instead of throwing. For a not-null property without a default that is null. Give it a default value, or declare it nullable with `RegisterProperty` (analyzer **CSLA0034**). A `string` with the `string.Empty` default and a value type are fine.

### Checking an Object Yourself

`NotNullInvariant.GetUnsatisfiedProperties(obj)` (namespace `Csla.Core`) returns the not-null properties that fail; `NotNullInvariant.Verify(obj)` throws `InvalidOperationException` naming them. An `ObjectFactory` that builds child objects by hand, without the child data portal, should call its protected `VerifyNotNullInvariant(obj)` on each one. Objects created with `new` or `ApplicationContext.CreateInstanceDI` are never checked.

## Generated Properties

In a project with nullable annotations enabled, `[CslaImplementProperties]` and `[CslaImplementPropertiesInterface<T>]` (see `Properties.md`) register each non-nullable property as a not-null property, and the generated getters have no `!`:

```csharp
[CslaImplementProperties]
public partial class Customer : BusinessBase<Customer>
{
    public partial string Name { get; set; }             // RegisterNotNullProperty<string>(nameof(Name), null, string.Empty)
    public partial int Age { get; set; }                 // RegisterNotNullProperty<int>(nameof(Age))
    public partial AddressEdit Address { get; private set; } // RegisterNotNullProperty<AddressEdit>(nameof(Address)): must be loaded
    public partial string? Notes { get; set; }           // RegisterProperty: nullable
}
```

These keep `RegisterProperty`:

* a property declared nullable (`T?`, including `Nullable<T>`);
* a property, or one of its accessors, with `[AllowNull]` or `[MaybeNull]`;
* a property whose type is an unconstrained generic type parameter;
* every property where nullable annotations are disabled.

A generated non-`string` reference property such as `Address` has no default value, so **every data portal operation that completes the object must load it**, or the property must be declared `T?`. To get the CSLA 10 output (`RegisterProperty` and `GetProperty(...)!`) for every generated property, set `<CslaGenerateNotNullProperties>false</CslaGenerateNotNullProperties>` in the project file (see `CslaClassLibrary.md`).

## `PropertyInfo<T>` Properties

### Why the Getters Return `P?`

For a `PropertyInfo<T>`, `GetProperty`, `ReadProperty`, `LazyGetProperty`, `LazyReadProperty`, `LazyGetPropertyAsync` and `LazyReadPropertyAsync` all return `P?`. The annotation is accurate, because each method can return the property's default value instead of a stored value:

* **Read access denied**: if an authorization rule denies `ReadProperty`, `GetProperty` returns the default value (it doesn't throw).
* **Never loaded**: a property that was never set returns its default value.
* **Async lazy load in progress**: `LazyGetPropertyAsync` and `LazyReadPropertyAsync` start loading and return the default value immediately. The real value arrives later with a `PropertyChanged` event.
* **The value is null**: for example, a lazy-load value generator that returns `null`.

The default value of a `string` property is `string.Empty`, not `null`, unless a different default is registered. For other reference types it is `null`.

The synchronous `LazyGetProperty` does **not** return null on first access. It runs the value generator immediately and returns the result.

### Nullable Property

```csharp
public static readonly PropertyInfo<Address> ShippingAddressProperty = RegisterProperty<Address>(nameof(ShippingAddress));
public Address? ShippingAddress
{
    get => GetProperty(ShippingAddressProperty);
    private set => LoadProperty(ShippingAddressProperty, value);
}
```

### Property with a Read Authorization Rule

A user who can't read the property gets `null`, so the property is nullable:

```csharp
public static readonly PropertyInfo<CreditSummary> CreditProperty = RegisterProperty<CreditSummary>(nameof(Credit));
public CreditSummary? Credit
{
    get => GetProperty(CreditProperty);
    private set => LoadProperty(CreditProperty, value);
}

protected override void AddBusinessRules()
{
    base.AddBusinessRules();
    BusinessRules.AddRule(new IsInRole(AuthorizationActions.ReadProperty, CreditProperty, "Manager"));
}
```

### Lazy-Loaded Children

#### Synchronous

`LazyGetProperty` fetches the child on first access and returns it. A not-null property can't be lazy loaded, so keep `PropertyInfo<T>` and apply `!` when the generator always returns an object:

```csharp
public static readonly PropertyInfo<LineItemList> LineItemsProperty =
    RegisterProperty<LineItemList>(nameof(LineItems), RelationshipTypes.LazyLoad);
public LineItemList LineItems
{
    get => LazyGetProperty(LineItemsProperty,
        () => ApplicationContext.GetRequiredService<IChildDataPortal<LineItemList>>().FetchChild(Id))!;
    private set => LoadProperty(LineItemsProperty, value);
}
```

The same pattern works when the generator fetches a root object through `IDataPortal<T>`:

```csharp
get => LazyGetProperty(FlexViewPanelsProperty,
    () => ApplicationContext.GetRequiredService<IDataPortal<FlexViewPanelChildGetter>>().Fetch(Id).FlexViewPanels)!;
```

#### Asynchronous

The first read returns `null`, so the property must be nullable. Pass `LazyGetPropertyAsync` a factory (`Func<Task<P>>`). The factory only runs when the value isn't loaded and isn't already loading, so reading the property again doesn't start another fetch:

```csharp
public static readonly PropertyInfo<ShipmentInfo> ShipmentProperty =
    RegisterProperty<ShipmentInfo>(nameof(Shipment), RelationshipTypes.LazyLoad);
public ShipmentInfo? Shipment =>
    LazyGetPropertyAsync(ShipmentProperty,
        () => ApplicationContext.GetRequiredService<IChildDataPortal<ShipmentInfo>>().FetchChildAsync(Id));
```

The getter only calls a property method, so it needs no CSLA0007 suppression and no `FieldManager.FieldExists` / `PropertyIsLoading` guard.

Don't pass a `Task<P>`:

```csharp
// Wrong: the Task<P> overload is obsolete (CS0618), and the task is created and
// started on every read, so every read starts another fetch
public ShipmentInfo? Shipment =>
    LazyGetPropertyAsync(ShipmentProperty,
        ApplicationContext.GetRequiredService<IChildDataPortal<ShipmentInfo>>().FetchChildAsync(Id));
```

When upgrading CSLA 10 code, replace the guarded getter (`if (FieldManager.FieldExists(...) || PropertyIsLoading(...)) return GetProperty(...);` plus a `[SuppressMessage]` for CSLA0007) with the factory form above.

Callers either handle `null` (UI data binding updates on `PropertyChanged`) or wait for the load:

```csharp
_ = order.Shipment;          // starts the load, returns null
await order.WaitForIdle();
var carrier = order.Shipment?.Carrier;
```

### Keeping `!` (CSLA 10 Compatible)

Code that must also build with CSLA 10 keeps `RegisterProperty` and applies `!` to the getter:

```csharp
public static readonly PropertyInfo<string> CustomerNameProperty = RegisterProperty<string>(nameof(CustomerName));
public string CustomerName
{
    get => GetProperty(CustomerNameProperty)!;
    set => SetProperty(CustomerNameProperty, value);
}
```

The `!` records your decision, and CSLA doesn't enforce it: if the property is never loaded, the getter returns null.

Analyzer **CSLA0007** ("Properties that use managed backing fields should only use Get/Set/Read/Load methods and nothing else") treats the null-forgiving operator on a property method call as part of the call, so `get => GetProperty(NameProperty)!;`, `get { return GetProperty(NameProperty)!; }` and `=> LazyGetProperty(...)!` are all accepted. Logic around the call, such as `"x" + GetProperty(NameProperty)!`, is still reported. CSLA 10 and CSLA 11 prereleases up to 11.0.0-alpha.2 report CSLA0007 on these getters by mistake; keep the `!` and ignore the warning there.

## Migrating Existing Properties

Where nullable annotations are enabled, two Info analyzers with code fixes move `PropertyInfo<T>` registrations to `RegisterNotNullProperty` (field type, registration, and the getters' `!`):

* **CSLA0037**: value types, `string` (the fix adds the `string.Empty` default) and properties with a non-null default. No new load paths needed, so **Fix All** is offered. Null writes change behavior: a defaulted non-`string` reference property starts throwing `ArgumentNullException`, and a `string` stores null as `string.Empty`.
* **CSLA0038**: other non-nullable reference types without a default, typically child objects. After the fix the property must be loaded on every Create and Fetch path, so review the data portal operations and fix one property at a time. Fix All isn't offered.

Properties declared nullable, lazy-loaded properties and properties used with a delayed-load method aren't reported.

## Common Mistakes

* **`#pragma warning disable CS8603` around getters**: hides the decision. Use a not-null property (or `!` in CSLA 10 compatible code).
* **Making a property nullable only to silence CS8603**: callers then have to null-check a value that's never null.
* **`RegisterNotNullProperty<string>(nameof(Name))` without the `string.Empty` default**: reads null until loaded and fails the data portal check.
* **A not-null child property that `[Create]` (or one `[Fetch]` overload, or `[CreateChild]`) doesn't load**: `InvalidOperationException` from the data portal (CSLA0033).
* **A not-null property with `LazyGetProperty`/`LazyGetPropertyAsync`/`LoadPropertyAsync`**: `NotSupportedException` (CSLA0036). Use `PropertyInfo<T>`.
* **A not-null non-`string` reference property marked `[DoNotSerialize]` or `[CalculatedProperty]` without a default**: CSLA0032 build error; it would be null after every data portal round trip.
* **`PropertyInfo<T?>` for a nullable property**: keep the type argument non-nullable.
* **Non-nullable property with `LazyGetPropertyAsync`**: the first read is always `null`.
* **Passing a `Task<P>` to `LazyGetPropertyAsync`**: obsolete (CS0618) and starts a new fetch on each read. Pass a factory: `() => portal.FetchChildAsync(Id)`.
* **Passing `null` as the factory**: doesn't compile (CS0121, ambiguous between the overloads).

## Related Documents

* `Properties.md`: property declaration patterns and the source generator
* `CslaClassLibrary.md`: `CslaGenerateNotNullProperties` build property
* `BusinessRulesAuthorization.md`: property authorization rules
* `Analyzers.md`: CSLA analyzer reference, including CSLA0007 and CSLA0032-CSLA0038
* CSLA sample: `Samples/NullablePropertiesExample` in the CSLA repository
