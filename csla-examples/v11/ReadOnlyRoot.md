# Read-Only Root Stereotype

The Read-Only Root stereotype represents an immutable business object that can be fetched but not modified. It's used for displaying data that users can view but not edit.

**Key Characteristics**:

* Can exist independently (not contained in a parent)
* Derives from `ReadOnlyBase<T>`
* All properties are read-only (private set)
* Only supports Fetch operation (no Create, Insert, Update, Delete)
* Supports authorization rules
* Often used for reports, lookups, and display-only data
* Declared `partial` so the CSLA 11 source generator can call its operation methods directly (analyzer `CSLA0024`)

**Common use cases**: Product catalog display, customer information lookup, report data, historical records.

## Implementation Example

This example demonstrates a read-only customer information object.

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using Csla;

namespace MyApp.Business
{
    [CslaImplementProperties]
    public partial class CustomerInfo : ReadOnlyBase<CustomerInfo>
    {
        public partial int Id { get; private set; }
        public partial string Name { get; private set; }
        public partial string Email { get; private set; }
        public partial DateTime CreatedDate { get; private set; }
        public partial bool IsActive { get; private set; }

        protected override void AddBusinessRules()
        {
            base.AddBusinessRules();
            
            // Property-level authorization: only Admin can view Email
            BusinessRules.AddRule(
                new Csla.Rules.CommonRules.IsInRole(
                    Csla.Rules.AuthorizationActions.ReadProperty,
                    EmailProperty,
                    "Admin"));
        }

        [ObjectAuthorizationRules]
        public static void AddObjectAuthorizationRules()
        {
            // Object-level authorization
            BusinessRules.AddRule(typeof(CustomerInfo),
                new Csla.Rules.CommonRules.IsInRole(
                    Csla.Rules.AuthorizationActions.GetObject,
                    "Admin", "Manager", "User"));
        }

        [Fetch]
        private async Task Fetch(int id, [Inject] ICustomerDal dal)
        {
            var data = await dal.GetAsync(id);
            
            if (data == null)
                throw new KeyNotFoundException($"Customer {id} not found");
            
            LoadProperty(IdProperty, data.Id);
            LoadProperty(NameProperty, data.Name);
            LoadProperty(EmailProperty, data.Email);
            LoadProperty(CreatedDateProperty, data.CreatedDate);
            LoadProperty(IsActiveProperty, data.IsActive);
        }
    }
}
```

## Using the Read-Only Root

### Fetching an Instance

```csharp
// Inject IDataPortal<CustomerInfo> via dependency injection
var customer = await customerInfoPortal.FetchAsync(customerId);

// Display in UI
lblName.Text = customer.Name;
lblEmail.Text = customer.Email;
```

### Strongly Typed Data Portal Calls (Optional)

Add `[DataPortalExtensions(Prefix = "Portal")]` to `CustomerInfo` and the source generator bundled in the `Csla` package creates a strongly typed `PortalFetchAsync(int id)` extension method (and a sync `PortalFetch(int id)`) on `IDataPortal<CustomerInfo>`:

```csharp
[CslaImplementProperties]
[DataPortalExtensions(Prefix = "Portal")]
public partial class CustomerInfo : ReadOnlyBase<CustomerInfo>
{
    // same as above
}

var customer = await customerInfoPortal.PortalFetchAsync(customerId); // compiler checks the int argument
```

Without a prefix, the method named `Fetch` would produce `FetchAsync(int id)`, which is hidden by the `IDataPortal<T>.FetchAsync(params object[])` instance method, so it is not generated (analyzer `CSLADP005`). Alternatively name the method `FetchById` to get `FetchByIdAsync(int id)`. See `DataPortalExtensions.md`.

### Read-Only Properties

All properties are read-only. Attempting to set a value will result in a compile error:

```csharp
var customer = await customerInfoPortal.FetchAsync(customerId);
// customer.Name = "New Name"; // Compile error - property is read-only
```

## Key Concepts

### When to Use Read-Only Root

**Use Read-Only Root when**:

* Data is for display only
* Users should not be able to modify the data
* Data comes from queries or views optimized for reading
* Implementing reports or read-only grids

**Use Editable Root when**:

* Users need to modify the data
* Data needs to be created, updated, or deleted

See `EditableRoot.md` for editable objects.

### Authorization

**Object-level authorization**: Controls who can fetch the object (defined with `[ObjectAuthorizationRules]`)

**Property-level authorization**: Controls who can read specific properties (defined in `AddBusinessRules()`)

### Data Portal Operations

Read-only roots only support:

* `[Fetch]` - Retrieve instance from database

No Create, Insert, Update, Delete, or DeleteSelf operations.

The method must have the `[Fetch]` attribute. In CSLA 11 the data portal no longer finds a method named `DataPortal_Fetch` by name. The read-only base classes also no longer contain private "not supported" `DataPortal_XYZ` methods, so calling an unsupported operation (such as an update) fails with the data portal's normal "method not found" error instead of a `NotSupportedException`.

### Not-Null Properties

In a nullable-enabled project the generator registers each non-nullable property of a `ReadOnlyBase` type with `RegisterNotNullProperty`, and the data portal checks them at the end of `[Fetch]`:

* `string` properties default to `string.Empty`, and value types are never null, so `CustomerInfo` above needs nothing extra. A denied read of `Email` returns `string.Empty`.
* A non-`string` reference property, such as a child object or list, has no default value. **Every `[Fetch]` overload must load it**, or the data portal throws `InvalidOperationException` naming the property (wrapped in `DataPortalException` for `IDataPortal<T>` callers). Analyzer CSLA0033 warns at build time.
* If only some fetch overloads load a property, or it can be absent, declare it `T?`.
* A non-`string` reference property with a read authorization rule returns null on a denied read: declare it `T?` (analyzer CSLA0034).

```csharp
public partial OrderItemInfoList RecentOrders { get; private set; }   // not-null: load in every [Fetch]
public partial CreditSummary? Credit { get; private set; }            // nullable: may be absent or hidden

[Fetch]
private async Task Fetch(int id, [Inject] ICustomerDal dal, [Inject] IChildDataPortal<OrderItemInfoList> ordersPortal)
{
    var data = await dal.GetAsync(id) ?? throw new KeyNotFoundException($"Customer {id} not found");
    LoadProperty(IdProperty, data.Id);
    LoadProperty(NameProperty, data.Name);
    LoadProperty(RecentOrdersProperty, await ordersPortal.FetchChildAsync(id));
}
```

### Performance

Read-only objects are lighter weight than editable objects:

* No change tracking
* No n-level undo
* No dirty state management
* Optimized for display scenarios

### Read-Only Objects with Children

Read-only roots can contain read-only child objects or lists. See `ReadOnlyChild.md` and `ReadOnlyChildList.md` for details.
