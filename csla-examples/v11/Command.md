# Command Stereotype

The Command stereotype is used for operations that don't fit the standard CRUD pattern. Commands encapsulate server-side operations like calculations, validations, or actions that don't involve managing object state.

**Common use cases**:

* Check if a record exists
* Perform calculations
* Execute business operations (e.g., ship order, archive invoice)
* Validate data without creating/fetching a full object

## Key Characteristics

* Derives from `CommandBase<T>`
* Uses `[Execute]` data portal operation
* Properties hold input parameters and output results
* Does not support business rules or n-level undo
* Lightweight - designed for simple operations
* Declared `partial` so the CSLA 11 source generator can call its `[Execute]` method directly (analyzer `CSLA0024`)

## Implementation Example

This example demonstrates a command that checks if a customer exists by email address.

```csharp
using System;
using System.Threading.Tasks;
using Csla;

namespace MyApp.Business
{
    [CslaImplementProperties]
    public partial class CustomerExists : CommandBase<CustomerExists>
    {
        // Output result
        public partial bool Exists { get; private set; }

        [Execute]
        private async Task Execute(string email, [Inject] ICustomerDal dal)
        {
            var customer = await dal.GetByEmailAsync(email);
            LoadProperty(ExistsProperty, customer != null);
        }
    }
}
```

> **Note:** Commands use `LoadProperty` to set property values since they don't have property setters in the traditional sense. The `CommandBase` class does not support business rules.

## Execution Pattern

### Execute and Evaluate (Recommended)

Pass input parameters directly to `ExecuteAsync`:

```csharp
// Inject IDataPortal<CustomerExists> via dependency injection
var command = await customerExistsPortal.ExecuteAsync("customer@example.com");
bool customerExists = command.Exists;
```

This is the modern, recommended approach where the command is created and executed in one call.

#### Strongly Typed Execute (Optional)

Add `[DataPortalExtensions(Prefix = "Portal")]` to the command class and the source generator bundled in the `Csla` package creates a `PortalExecuteAsync(string email)` extension method (and a sync `PortalExecute(string email)`) on `IDataPortal<CustomerExists>`, so the compiler checks the criteria:

```csharp
[CslaImplementProperties]
[DataPortalExtensions(Prefix = "Portal")]
public partial class CustomerExists : CommandBase<CustomerExists>
{
    // same as above
}

var command = await customerExistsPortal.PortalExecuteAsync("customer@example.com");
bool customerExists = command.Exists;
```

Without a prefix, a method named `Execute` would produce `ExecuteAsync(string email)`, which is hidden by the `IDataPortal<T>.ExecuteAsync(params object[])` instance method, so it is not generated (analyzer `CSLADP005`). You can also give the operation method a distinct name, such as `CheckEmail`, to get `CheckEmailAsync(string email)`. See `DataPortalExtensions.md`.

### Create, Load, Execute, Evaluate (Alternative)

For scenarios where you need to set multiple input properties before execution:

```csharp
[CslaImplementProperties]
public partial class ProcessOrder : CommandBase<ProcessOrder>
{
    // Input properties
    public partial int OrderId { get; set; }
    public partial DateTime ShipDate { get; set; }
    
    // Output property
    public partial string TrackingNumber { get; private set; }

    // Required for processOrderPortal.CreateAsync(); CommandBase has no default create
    [Create]
    private void Create()
    {
    }

    [Execute]
    private async Task Execute([Inject] IOrderDal dal)
    {
        var tracking = await dal.ShipOrderAsync(
            ReadProperty(OrderIdProperty), 
            ReadProperty(ShipDateProperty));
        LoadProperty(TrackingNumberProperty, tracking);
    }
}
```

Usage:

```csharp
var command = await processOrderPortal.CreateAsync();
command.OrderId = 12345;
command.ShipDate = DateTime.Today;
command = await processOrderPortal.ExecuteAsync(command);
string tracking = command.TrackingNumber;
```

#### Create and Execute in One Call (CSLA 11.0.1 and later)

When the inputs are criteria of the `[Create]` method and `[Execute]` has no criteria, add `[DataPortalExtensions]` and call the generated `CreateAndExecute` method:

```csharp
[CslaImplementProperties]
[DataPortalExtensions(Prefix = "Portal")]
public partial class OrderExists : CommandBase<OrderExists>
{
    public partial string OrderNumber { get; private set; }
    public partial bool Exists { get; private set; }

    [Create, RunLocal]
    private void Create(string orderNumber)
    {
        LoadProperty(OrderNumberProperty, orderNumber);
    }

    [Execute]
    private async Task Execute([Inject] IOrderDal dal)
    {
        LoadProperty(ExistsProperty, await dal.ExistsAsync(ReadProperty(OrderNumberProperty)));
    }
}
```

```csharp
// RIGHT: runs [Create] with the criteria, then [Execute]
var command = await orderExistsPortal.PortalCreateAndExecuteAsync("4711");

// RIGHT: same result in two steps, using the generated overload that takes the command
var command = await orderExistsPortal.PortalCreateAsync("4711");
command = await orderExistsPortal.PortalExecuteAsync(command);

// WRONG: executes a new command without calling [Create], so OrderNumber is empty.
// It compiles, and no analyzer reports it.
var command = await orderExistsPortal.PortalExecuteAsync();
```

In CSLA 11.0.0, `PortalCreateAndExecuteAsync` and the `PortalExecuteAsync(command)` overload don't exist: call `PortalCreateAsync(...)` and then `ExecuteAsync(command)`. For a new command, prefer passing the inputs as criteria of `[Execute]` (see [Execute and Evaluate](#execute-and-evaluate-recommended)), which makes one data portal call. See `DataPortalExtensions.md`.

## Execute Method Requirements (CSLA 11)

* The method must have the `[Execute]` attribute. The data portal no longer finds a method named `DataPortal_Execute` by name, and an attribute-less method is never called (analyzer `CSLA0014` warns and its code fix adds the attribute).
* With the attribute, the method can have any name and be `private`.
* `CommandBase` no longer contains private "not supported" `DataPortal_XYZ` methods, so calling an operation a command doesn't implement (such as fetch) fails with the data portal's normal "method not found" error.
* If the command holds business objects in managed properties, the server-side data portal waits after create, fetch or execute until those objects are idle (their async rules finished) before returning the command, and throws `TimeoutException` after `DefaultWaitForIdleTimeoutInSeconds` (default 90). Objects kept in private fields aren't covered: `await obj.WaitForIdle()` in the `Execute` method.

## Not-Null Properties in Commands (CSLA 11)

In a nullable-enabled project the generator registers each non-nullable command property with `RegisterNotNullProperty`. `bool`, `int`, `DateTime` and other value types are never null, and a `string` (such as `TrackingNumber` above) defaults to `string.Empty`, so the examples above need nothing extra. A non-`string` reference property has no default value:

* The data portal checks the command at the **end of `[Execute]`** and throws `InvalidOperationException` naming every not-null property that is still null (wrapped in `DataPortalException` for `IDataPortal<T>` callers; read `BusinessException`). **Load every output object on every path through `[Execute]`**, or declare it `T?`.
* A command's `[Create]` isn't checked, and the inputs of a command sent with `ExecuteAsync(command)` aren't checked before `[Execute]` runs, so a not-null input can still be null inside `[Execute]`. Pass required reference-type inputs as criteria instead, or declare them `T?` and check them.
* Writing null to a not-null non-`string` property throws `ArgumentNullException`.

```csharp
[CslaImplementProperties]
public partial class ShipOrder : CommandBase<ShipOrder>
{
    // Output object: not-null, so every [Execute] path must load it
    public partial ShipmentResult Result { get; private set; }

    // Optional output: nullable, not checked
    public partial string? Warning { get; private set; }

    [Execute]
    private async Task Execute(int orderId, ShippingOptions options, [Inject] IOrderDal dal)
    {
        // Required reference-type input passed as criteria, not as a not-null property
        var result = await dal.ShipOrderAsync(orderId, options);
        LoadProperty(ResultProperty, result);
        if (result.IsDelayed)
            LoadProperty(WarningProperty, "Shipment is delayed");
    }
}
```

```csharp
// Wrong: Result is left null when the order is already shipped, so the data portal
// throws InvalidOperationException after Execute returns
if (alreadyShipped) return;

// Right: load a value on every path, or declare the property ShipmentResult?
if (alreadyShipped)
{
    LoadProperty(ResultProperty, ShipmentResult.AlreadyShipped);
    return;
}
```

## Authorization

A command has no `AddBusinessRules` and no `ExecuteObject` action. The data portal authorizes it with per-type rules:

| Call | Action checked | Checked against |
| --- | --- | --- |
| `ExecuteAsync(criteria)` / generated `...ExecuteAsync(...)` | **`EditObject`** | The command type, with the criteria, before `[Execute]` runs |
| `ExecuteAsync(command)` (create, load, execute pattern) | **`EditObject`** | The command object |
| `CreateAsync()` | `CreateObject` | The command type |
| Generated `...CreateAndExecuteAsync(...)` (11.0.1 and later) | `CreateObject`, then `EditObject` | The command type for the create, then the command object |

A denied call throws `Csla.Security.SecurityException` ("User not authorized to execute object type ...") on the client, before anything reaches the server.

Register the rules in a static `[ObjectAuthorizationRules]` method on the command:

```csharp
using Csla.Rules;
using Csla.Rules.CommonRules;

// inside ProcessOrder
[ObjectAuthorizationRules]
public static void AddObjectAuthorizationRules(IAddObjectAuthorizationRulesContext context)
{
    // Running the command is an EditObject check
    Csla.Rules.BusinessRules.AddRule(typeof(ProcessOrder),
        new IsInRole(AuthorizationActions.EditObject, "Shipping", "Admin"));

    // Only needed for the create, load, execute pattern (CreateAsync)
    Csla.Rules.BusinessRules.AddRule(typeof(ProcessOrder),
        new IsInRole(AuthorizationActions.CreateObject, "Shipping", "Admin"));
}
```

```csharp
// WRONG: ExecuteMethod is for methods on a business object (CanExecuteMethod);
// the data portal never checks it for a command, so everyone can run it
Csla.Rules.BusinessRules.AddRule(typeof(ProcessOrder),
    new IsInRole(AuthorizationActions.ExecuteMethod, "Shipping"));
```

UI code checks the same action to enable the button or link that runs the command:

```csharp
shipButton.Enabled = Csla.Rules.BusinessRules.HasPermission(
    applicationContext, AuthorizationActions.EditObject, typeof(ProcessOrder));
```

See `UiAuthorization.md` and `BusinessRulesAuthorization.md`.

## Property Access in Commands

* Use `LoadProperty()` to set output values in the `Execute` method
* Use `ReadProperty()` to read input values in the `Execute` method
* Properties can be read-write (inputs) or read-only with private setter (outputs)

## Dependency Injection

Use `[Inject]` attribute to inject DAL interfaces or services into the `Execute` method. Registration happens in the application startup configuration.
