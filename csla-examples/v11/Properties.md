# Implementing CSLA Properties

In CSLA 11, properties are defined using the `partial` keyword in combination with the `[CslaImplementProperties]` attribute on the containing class. The code generator automatically implements the property backing fields and accessor methods.

> **Note:** You can still declare CSLA properties using the explicit `RegisterProperty`/`RegisterNotNullProperty`/`GetProperty`/`SetProperty` style (see `NullableProperties.md`), but code generation is the recommended approach.

## Setup in CSLA 11

The property generator ships inside the `Csla` NuGet package and runs automatically in any C# project that references `Csla`. There is nothing else to install.

* `[CslaImplementProperties]`, `[CslaImplementPropertiesInterface<T>]` and `[CslaIgnoreProperty]` are defined in `Csla.dll`, in the `Csla` namespace, so `using Csla;` is all you need.
* Do NOT reference the `Csla.Generator.AutoImplementProperties.CSharp` package. It is retired in CSLA 11, and a leftover `PackageReference` (or `PackageVersion`) causes build error `CSLABUILD001`.
* The class (and every containing type) must be `partial`. Classes that also declare data portal operation methods should be `partial` anyway, so the bundled data portal generator can call those methods directly (analyzer `CSLA0024`).

## Property Declaration Syntax

### Class with Generated Properties

```csharp
using Csla;

namespace MyApp.Business
{
    [CslaImplementProperties]
    public partial class Customer : BusinessBase<Customer>
    {
        // Properties are declared as partial
        public partial int Id { get; private set; }
        public partial string Name { get; set; }
    }
}
```

**What CSLA Generates**:

For each partial property, CSLA generates:

* A static property info field (e.g., `NameProperty`): `NotNullPropertyInfo<T>` for a non-nullable property in a nullable-enabled project, otherwise `PropertyInfo<T>` (see [Nullability and Not-Null Properties](#nullability-and-not-null-properties))
* Property getter/setter implementation using `GetProperty` and `SetProperty`
* Automatic participation in rules engine, change tracking, and serialization

## Nullability and Not-Null Properties

In a project with `<Nullable>enable</Nullable>`, `[CslaImplementProperties]` and `[CslaImplementPropertiesInterface<T>]` register each **non-nullable** property with `RegisterNotNullProperty`. The typed `GetProperty` of a `NotNullPropertyInfo<T>` returns `T`, so the generated getter has no `!`.

```csharp
[CslaImplementProperties]
public partial class OrderEdit : BusinessBase<OrderEdit>
{
    public partial int Id { get; private set; }
    // NotNullPropertyInfo<int> IdProperty = RegisterNotNullProperty<int>(nameof(Id));

    public partial string CustomerName { get; set; }
    // NotNullPropertyInfo<string> CustomerNameProperty = RegisterNotNullProperty<string>(nameof(CustomerName), null, string.Empty);

    public partial OrderItemList Items { get; private set; }
    // NotNullPropertyInfo<OrderItemList> ItemsProperty = RegisterNotNullProperty<OrderItemList>(nameof(Items));
    // No default value: every [Create] and [Fetch] MUST load it

    public partial string? Notes { get; set; }
    // PropertyInfo<string?> NotesProperty = RegisterProperty<string?>(nameof(Notes));
}
```

* **`string`** gets the default `string.Empty`. Writing null stores `string.Empty`; it never throws.
* **Value types** are never null.
* **Any other reference type** (child objects, lists, `byte[]`, `List<T>`) has no default value. Writing null throws `ArgumentNullException`, and the data portal throws `InvalidOperationException` (wrapped in `DataPortalException` for `IDataPortal<T>` callers) at the end of Create, Fetch, Execute and Update, and at the start of Update, if the property is still null. **Load it in every `[Create]`, `[Fetch]`, `[CreateChild]` and `[FetchChild]`** (analyzer CSLA0033 warns when an operation doesn't), or declare it `T?`.

These keep `RegisterProperty` (getter returns `T?`, no data portal check):

* properties declared nullable (`T?`, including `Nullable<T>`);
* properties (or accessors) with `[AllowNull]` or `[MaybeNull]`;
* properties whose type is an unconstrained generic type parameter;
* every property where nullable annotations are disabled.

Declare a property `T?` when it can legitimately be null, is loaded only by some fetch shapes, has a read authorization rule and is a non-`string` reference type, or isn't serialized. To get the CSLA 10 output (`RegisterProperty` plus `GetProperty(...)!`) for every generated property, set `<CslaGenerateNotNullProperties>false</CslaGenerateNotNullProperties>` in the project file (see `CslaClassLibrary.md`). See `NullableProperties.md` for all not-null rules.

## Generic Classes

The generator supports generic classes, and classes nested in generic classes: the generated partial keeps the class's type parameters. Properties whose type is a type parameter (`T`, `T?`, `T[]`) are generated with that type.

```csharp
[CslaImplementProperties]
public partial class LookupItem<TKey> : ReadOnlyBase<LookupItem<TKey>>
    where TKey : notnull
{
    public partial TKey Key { get; private set; }        // not-null: TKey is constrained to notnull
    public partial string Name { get; private set; }
}
```

A property of an unconstrained type parameter (or one constrained only to `class?`) keeps `RegisterProperty`. A `notnull`, `class` or `struct` constraint, or a base class constraint, makes it a not-null property.

## Types of Property

Properties may be read-write, read-only, private, or ignored by CSLA.

### Read-Write Property

Used in editable objects where users can modify the value.

```csharp
public partial string Name { get; set; }
```

**Use in**: `BusinessBase<T>` (editable root and editable child)

### Read-Only Property

Has public getter with private setter. Used for properties set only by data portal operations or business logic.

```csharp
public partial int Id { get; private set; }
public partial DateTime CreatedDate { get; private set; }
```

**Use in**:

* `BusinessBase<T>` (for ID, timestamps, calculated fields)
* `ReadOnlyBase<T>` (all properties are read-only)
* `CommandBase<T>` (output/result properties)

### Private Property

Used for internal state management. Value is available to rules engine and serialized, but not exposed publicly.

```csharp
private partial DateTime LastModified { get; set; }
private partial string InternalToken { get; set; }
```

**Use cases**:

* Tracking internal state
* Temporary values needed by business rules
* Values that should serialize but not be public API

### CSLA Ignored Property

Excluded from CSLA processing - no rules engine, no serialization, no change tracking.

```csharp
[CslaIgnoreProperty]
public string DisplayText { get; set; }

[CslaIgnoreProperty]
public DateTime LocalCalculation => CreatedDate.ToLocalTime();
```

**Use cases**:

* UI-only calculated properties
* Properties managed manually
* Temporary display values

**Important**: Ignored properties are NOT partial - you must provide the full implementation.

## Data Annotations

CSLA automatically converts `System.ComponentModel.DataAnnotations` attributes into business rules.

### Built-In Annotations

All of these are available in the `System.ComponentModel.DataAnnotations` namespace:

```csharp
[Display(Name = "Full Name")]          // Friendly name (supports localization)
[Required]                              // Property must have a value
[StringLength(50)]                      // Maximum string length
[StringLength(50, MinimumLength = 2)]   // Min and max length
[Range(1, 100)]                         // Numeric range
[EmailAddress]                          // Email format validation
[Phone]                                 // Phone format validation
[Url]                                   // URL format validation
[RegularExpression(@"pattern")]         // Custom regex pattern
[CreditCard]                            // Credit card number validation
[Compare("OtherProperty")]              // Compare two property values
[MaxLength(100)]                        // Maximum array/string length
[MinLength(2)]                          // Minimum array/string length
[FileExtensions]                        // Valid file extensions
```

### Example with Multiple Annotations

```csharp
[CslaImplementProperties]
public partial class Customer : BusinessBase<Customer>
{
    public partial int Id { get; private set; }
    
    [Display(Name = "Full Name")]
    [Required]
    [StringLength(100, MinimumLength = 2)]
    public partial string Name { get; set; }
    
    [Required]
    [EmailAddress]
    [StringLength(255)]
    public partial string Email { get; set; }
    
    [Range(18, 120)]
    public partial int Age { get; set; }
    
    [Phone]
    public partial string PhoneNumber { get; set; }
    
    public partial DateTime CreatedDate { get; private set; }
}
```

## Property Backing Fields

CSLA generates a static property info field for each property with the suffix "Property".

```csharp
public partial string Name { get; set; }
// Generates (nullable enabled): public static readonly NotNullPropertyInfo<string> NameProperty
// Generates (nullable disabled, or CslaGenerateNotNullProperties=false): public static readonly PropertyInfo<string> NameProperty
```

`NotNullPropertyInfo<T>` derives from `PropertyInfo<T>`, so the field works anywhere an `IPropertyInfo` or `PropertyInfo<T>` is expected (rules, `LoadProperty`, `ReadProperty`). For a not-null property, `ReadProperty` returns `T`, not `T?`.

**Usage in code**:

```csharp
// In data portal operations
LoadProperty(NameProperty, data.Name);          // Set without triggering rules
var name = ReadProperty(NameProperty);          // Read internal value

// In business rules
BusinessRules.AddRule(new Required(NameProperty));
BusinessRules.AddRule(new MaxLength(NameProperty, 50));
```

## Calculated Properties

There are two kinds of calculated property. Pick by whether rules, data binding or other rules need the value as a managed property.

### Computed on read (plain C# property)

No backing field, not serialized, no rules, computed every time it's read. Don't make it `partial`.

```csharp
[CslaImplementProperties]
public partial class OrderItem : BusinessBase<OrderItem>
{
    public partial int Quantity { get; set; }
    public partial decimal Price { get; set; }

    // Not partial: no PropertyInfo, no rules, no change tracking
    public decimal LineTotal => Quantity * Price;
}
```

Use this for simple display values. It raises no `PropertyChanged` of its own, so UI bound to it doesn't refresh when `Quantity` changes unless you raise it yourself.

### Calculated by business rules (`[CalculatedProperty]`)

Use a managed property marked `[CalculatedProperty]` (namespace `Csla`) when a business rule sets the value with `context.AddOutValue`, other rules use it as input, or the UI needs `PropertyChanged` for it. A calculated property:

* is not serialized;
* never marks the object dirty, whether set by a rule, `SetProperty` or `LoadProperty`;
* is recalculated after deserialization (data portal round trip, `Clone()`), by rerunning the rules whose primary property is the calculated property.

```csharp
[CslaImplementProperties]
public partial class Order : BusinessBase<Order>
{
    public partial decimal Subtotal { get; set; }
    public partial decimal TaxRate { get; set; }

    [CalculatedProperty]
    public partial decimal Total { get; private set; }   // no setter, or a private setter (CSLA0026)

    protected override void AddBusinessRules()
    {
        base.AddBusinessRules();
        BusinessRules.AddRule(new CalcTotal(TotalProperty, SubtotalProperty, TaxRateProperty));
        BusinessRules.AddRule(new Dependency(SubtotalProperty, TotalProperty));
        BusinessRules.AddRule(new Dependency(TaxRateProperty, TotalProperty));
    }
}
```

* Only in `BusinessBase` types (CSLA0027). Intended for simple values, not child objects or lists.
* A calculated property isn't serialized, so a not-null one of a non-`string` reference type needs a default value or a `T?` declaration (CSLA0032, a build error). Value types and generated `string` properties are fine.
* Don't call `MarkClean()` / `MarkOld()` after `CheckRules()` to undo dirtiness caused by calculated values; mark the property `[CalculatedProperty]` instead.

See `CalculatedProperties.md` for the rule implementation and details.

## Lazy-Loaded Properties

Use `LazyGetPropertyAsync` (in `BusinessBase` and `ReadOnlyBase`) with a factory `Func<Task<P>>`. The factory only runs when the value isn't loaded and isn't already loading. The first read returns `null` and the value arrives later with `PropertyChanged`, so declare the property nullable. Lazy properties are hand-written (not `partial`).

Register a lazy-loaded property with `RegisterProperty` (`PropertyInfo<T>`), never `RegisterNotNullProperty`. The delayed-load methods (`LazyGetProperty`, `LazyGetPropertyAsync`, `LazyReadProperty`, `LazyReadPropertyAsync`, `LoadPropertyAsync`) throw `NotSupportedException` for a not-null property, and analyzer CSLA0036 reports it as a build error. If such a property comes from the generator, declare it `T?` so it is registered with `RegisterProperty`.

```csharp
public static readonly PropertyInfo<ShipmentInfo> ShipmentProperty =
    RegisterProperty<ShipmentInfo>(nameof(Shipment), RelationshipTypes.LazyLoad);

public ShipmentInfo? Shipment =>
    LazyGetPropertyAsync(ShipmentProperty,
        () => ApplicationContext.GetRequiredService<IChildDataPortal<ShipmentInfo>>().FetchChildAsync(Id));
```

Wrong → right:

```csharp
// Wrong: passes a Task<P>. The task starts on every read (extra fetches), and the
// Task<P> overloads are obsolete (CS0618).
public ShipmentInfo? Shipment =>
    LazyGetPropertyAsync(ShipmentProperty, portal.FetchChildAsync(Id));

// Right: pass a factory
public ShipmentInfo? Shipment =>
    LazyGetPropertyAsync(ShipmentProperty, () => portal.FetchChildAsync(Id));
```

* No `FieldManager.FieldExists` / `PropertyIsLoading` guard is needed, and no CSLA0007 suppression.
* Passing `null` as the second argument doesn't compile (`CS0121`, ambiguous between the two overloads).
* If the factory throws, returns `null` or returns a failed task, the object raises `UnhandledAsyncException`, the getter returns the default value, and the next read calls the factory again.
* `LazyReadPropertyAsync(property, factory)` is the same without the read authorization check.

## Property Access Patterns

### In Data Portal Operations

Use `LoadProperty` and `ReadProperty`:

```csharp
[Fetch]
private async Task Fetch(int id, [Inject] ICustomerDal dal)
{
    var data = await dal.GetAsync(id);
    
    // Load without triggering validation or change tracking
    LoadProperty(IdProperty, data.Id);
    LoadProperty(NameProperty, data.Name);
    
    await BusinessRules.CheckRulesAsync();
}

[Insert]
private async Task Insert([Inject] ICustomerDal dal)
{
    // Read values to send to DAL
    var data = new CustomerData
    {
        Name = ReadProperty(NameProperty),
        Email = ReadProperty(EmailProperty)
    };
    
    var result = await dal.InsertAsync(data);
    LoadProperty(IdProperty, result.Id);
}
```

**Alternative: Using `BypassPropertyChecks`**

You can also use normal property syntax with `BypassPropertyChecks` to bypass authorization and validation:

```csharp
[Fetch]
private async Task Fetch(int id, [Inject] ICustomerDal dal)
{
    var data = await dal.GetAsync(id);
    
    using (BypassPropertyChecks)
    {
        // Normal property syntax, but bypasses authorization and validation
        Id = data.Id;
        Name = data.Name;
        Email = data.Email;
        CreatedDate = data.CreatedDate;
    }
    
    await BusinessRules.CheckRulesAsync();
}

[Update]
private async Task Update([Inject] ICustomerDal dal)
{
    using (BypassPropertyChecks)
    {
        // Read properties even if user doesn't have read authorization
        var data = new CustomerData
        {
            Id = Id,
            Name = Name,
            Email = Email
        };
        
        var result = await dal.UpdateAsync(data);
        ModifiedDate = result.ModifiedDate;
        ModifiedBy = result.ModifiedBy;
    }
}
```

**When to use each approach:**

* **`LoadProperty`/`ReadProperty`** - Explicit control, clearer intent, bypasses authorization and validation
* **`BypassPropertyChecks`** - More natural property syntax, useful when setting many properties at once
* Both approaches bypass authorization rules and don't trigger change tracking or validation

### In Business Logic

Use normal property syntax:

```csharp
[CslaImplementProperties]
public partial class Customer : BusinessBase<Customer>
{
    public partial string FirstName { get; set; }
    public partial string LastName { get; set; }
    
    public void UpdateName(string first, string last)
    {
        // Normal property syntax in business methods
        FirstName = first;
        LastName = last;
    }
}
```

## Commands and Read-Only Objects

### Command Properties

Commands use `LoadProperty` to set output values:

```csharp
[CslaImplementProperties]
public partial class CheckCustomerExists : CommandBase<CheckCustomerExists>
{
    public partial bool Exists { get; private set; }
    
    [Execute]
    private async Task Execute(string email, [Inject] ICustomerDal dal)
    {
        var customer = await dal.GetByEmailAsync(email);
        LoadProperty(ExistsProperty, customer != null);
    }
}
```

### Read-Only Object Properties

All properties in read-only objects have private setters:

```csharp
[CslaImplementProperties]
public partial class CustomerInfo : ReadOnlyBase<CustomerInfo>
{
    public partial int Id { get; private set; }
    public partial string Name { get; private set; }
    public partial string Email { get; private set; }
    
    [FetchChild]
    private void FetchChild(CustomerData data)
    {
        LoadProperty(IdProperty, data.Id);
        LoadProperty(NameProperty, data.Name);
        LoadProperty(EmailProperty, data.Email);
    }
}
```

## Best Practices

1. **Use partial properties** for all CSLA-managed properties in CSLA 11
2. **Use data annotations** for common validation rules instead of manual rules
3. **Use read-only properties** (private set) for IDs, timestamps, and system-managed values
4. **Use calculated properties** (non-partial) for derived values
5. **Use LoadProperty/ReadProperty** in data portal operations
6. **Use normal property syntax** in business logic and UI code
7. **Group related properties** with blank lines for readability
8. **Match nullability to reality**: declare a property `T?` when it can be null; otherwise it is a not-null property and every `[Create]`/`[Fetch]`/`[CreateChild]`/`[FetchChild]` must load it (child objects especially). In hand-written properties, use `RegisterNotNullProperty` (with `string.Empty` as the default for a `string`) for values that are never null (see `NullableProperties.md`)

## Common Patterns

### Entity with ID and Audit Fields

```csharp
[CslaImplementProperties]
public partial class Customer : BusinessBase<Customer>
{
    // Primary key - read-only
    public partial int Id { get; private set; }
    
    // User-editable properties
    [Required, StringLength(100)]
    public partial string Name { get; set; }
    
    [Required, EmailAddress]
    public partial string Email { get; set; }
    
    // Audit fields - read-only
    public partial DateTime CreatedDate { get; private set; }
    public partial string CreatedBy { get; private set; }
    public partial DateTime? ModifiedDate { get; private set; }
    public partial string ModifiedBy { get; private set; }
}
```

### Parent with Child Reference

```csharp
[CslaImplementProperties]
public partial class Order : BusinessBase<Order>
{
    public partial int Id { get; private set; }
    public partial DateTime OrderDate { get; set; }
    
    // Child object property - read-only, populated by data portal.
    // Not-null (no default value), so every [Create] and [Fetch] must load it.
    public partial OrderItemList Items { get; private set; }

    [Create]
    private async Task Create([Inject] IChildDataPortal<OrderItemList> itemsPortal)
    {
        LoadProperty(OrderDateProperty, DateTime.Today);
        LoadProperty(ItemsProperty, await itemsPortal.CreateChildAsync());   // empty child list
        await BusinessRules.CheckRulesAsync();
    }

    [Fetch]
    private async Task Fetch(int id, [Inject] IOrderDal dal, [Inject] IChildDataPortal<OrderItemList> itemsPortal)
    {
        var data = await dal.GetAsync(id);
        LoadProperty(IdProperty, data.Id);
        LoadProperty(OrderDateProperty, data.OrderDate);
        LoadProperty(ItemsProperty, await itemsPortal.FetchChildAsync(data.Id));
        await BusinessRules.CheckRulesAsync();
    }
}
```

If a `[Create]` or `[Fetch]` doesn't load `Items`, the data portal throws `InvalidOperationException` naming `Items` (wrapped in `DataPortalException` for `IDataPortal<T>` callers), and CSLA0033 warns at build time. If `Items` is optional, declare it `OrderItemList?` instead.
