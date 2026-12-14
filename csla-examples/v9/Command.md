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

## Implementation Example

This example demonstrates a command that checks if a customer exists by email address.

```csharp
using System;
using System.Threading.Tasks;
using Csla;

namespace MyApp.Business
{
    public class CustomerExists : CommandBase<CustomerExists>
    {
        // Output result
        public static readonly PropertyInfo<bool> ExistsProperty = RegisterProperty<bool>(nameof(Exists));
        public bool Exists
        {
            get => ReadProperty(ExistsProperty);
            private set => LoadProperty(ExistsProperty, value);
        }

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

### Create, Load, Execute, Evaluate (Alternative)

For scenarios where you need to set multiple input properties before execution:

```csharp
public class ProcessOrder : CommandBase<ProcessOrder>
{
    // Input properties
    public static readonly PropertyInfo<int> OrderIdProperty = RegisterProperty<int>(nameof(OrderId));
    public int OrderId
    {
        get => ReadProperty(OrderIdProperty);
        set => LoadProperty(OrderIdProperty, value);
    }

    public static readonly PropertyInfo<DateTime> ShipDateProperty = RegisterProperty<DateTime>(nameof(ShipDate));
    public DateTime ShipDate
    {
        get => ReadProperty(ShipDateProperty);
        set => LoadProperty(ShipDateProperty, value);
    }
    
    // Output property
    public static readonly PropertyInfo<string> TrackingNumberProperty = RegisterProperty<string>(nameof(TrackingNumber));
    public string TrackingNumber
    {
        get => ReadProperty(TrackingNumberProperty);
        private set => LoadProperty(TrackingNumberProperty, value);
    }

    // Required for processOrderPortal.CreateAsync(); CommandBase has no usable default create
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

## Authorization

A command has no `AddBusinessRules` and no `ExecuteObject` action. The data portal authorizes it with per-type rules:

| Call | Action checked | Checked against |
| --- | --- | --- |
| `ExecuteAsync(criteria)` / generated `...ExecuteAsync(...)` | **`EditObject`** | The command type, with the criteria, before `[Execute]` runs |
| `ExecuteAsync(command)` (create, load, execute pattern) | **`EditObject`** | The command object |
| `CreateAsync()` | `CreateObject` | The command type |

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
