# Business Rules: Object-Level Rules

Object-level rules validate or authorize the business object as a whole, rather than individual properties. These rules are essential for cross-property validation and object-level authorization.

## Overview

Most business rules are property-level rules that validate or calculate individual property values. However, many business scenarios require validating relationships between multiple properties or authorizing actions on entire objects.

**Object-level rules:**
- Have no primary property (`PrimaryProperty` is `null`)
- Validate relationships between multiple properties
- Check overall object state
- Control object-level authorization (Create, Get, Edit, Delete)
- Run when `CheckRules()` or `CheckRulesAsync()` is called
- Do **not** run when a property is set, unless you override `CheckPropertyRules` (see [Running Object-Level Rules When a Property Changes](#running-object-level-rules-when-a-property-changes))

## Object-Level Validation Rules

### Basic Object-Level Validation

Create a rule without specifying a primary property:

```csharp
public class ValidDateRange : BusinessRule
{
    private IPropertyInfo _startDateProperty;
    private IPropertyInfo _endDateProperty;

    public ValidDateRange(IPropertyInfo startDateProperty, IPropertyInfo endDateProperty)
        : base(null)  // No primary property - this is an object-level rule
    {
        _startDateProperty = startDateProperty;
        _endDateProperty = endDateProperty;

        InputProperties.Add(startDateProperty);
        InputProperties.Add(endDateProperty);
    }

    protected override void Execute(IRuleContext context)
    {
        DateTime startDate = (DateTime)context.InputPropertyValues[_startDateProperty];
        DateTime endDate = (DateTime)context.InputPropertyValues[_endDateProperty];

        if (startDate > endDate)
        {
            // Object-level error - not associated with a specific property
            context.AddErrorResult("Start date must be before end date");
        }
    }
}
```

**Usage:**

```csharp
protected override void AddBusinessRules()
{
    base.AddBusinessRules();

    // Property-level rules
    BusinessRules.AddRule(new Required(StartDateProperty));
    BusinessRules.AddRule(new Required(EndDateProperty));

    // Object-level rule
    BusinessRules.AddRule(new ValidDateRange(StartDateProperty, EndDateProperty));
}

// Run object-level rules whenever a property is set
protected override void CheckPropertyRules(IPropertyInfo property)
{
    base.CheckPropertyRules(property);
    CheckObjectRules();
}
```

**Key Points:**
- Pass `null` as the primary property to create an object-level rule
- Object-level errors appear in `BusinessRules.BrokenRules` but not associated with a specific property
- Setting `StartDate` or `EndDate` does not run the rule by itself; the `CheckPropertyRules` override does that
- Never use `Dependency(property, null)` to trigger object-level rules; it throws an exception

### Multi-Property Validation

Validate complex relationships between multiple properties:

```csharp
public class ValidOrderState : BusinessRule
{
    private IPropertyInfo _statusProperty;
    private IPropertyInfo _approvedDateProperty;
    private IPropertyInfo _approvedByProperty;

    public ValidOrderState(
        IPropertyInfo statusProperty,
        IPropertyInfo approvedDateProperty,
        IPropertyInfo approvedByProperty)
        : base(null)  // Object-level rule
    {
        _statusProperty = statusProperty;
        _approvedDateProperty = approvedDateProperty;
        _approvedByProperty = approvedByProperty;

        InputProperties.Add(statusProperty);
        InputProperties.Add(approvedDateProperty);
        InputProperties.Add(approvedByProperty);
    }

    protected override void Execute(IRuleContext context)
    {
        string status = (string)context.InputPropertyValues[_statusProperty];
        DateTime? approvedDate = (DateTime?)context.InputPropertyValues[_approvedDateProperty];
        string approvedBy = (string)context.InputPropertyValues[_approvedByProperty];

        if (status == "Approved")
        {
            // If approved, must have approval date and approver
            if (!approvedDate.HasValue)
                context.AddErrorResult("Approved orders must have an approval date");

            if (string.IsNullOrWhiteSpace(approvedBy))
                context.AddErrorResult("Approved orders must specify who approved them");
        }
        else
        {
            // If not approved, should NOT have approval data
            if (approvedDate.HasValue || !string.IsNullOrWhiteSpace(approvedBy))
                context.AddWarningResult("Approval information will be cleared when status is not 'Approved'");
        }
    }
}
```

### Business Logic Validation

Validate business logic that spans multiple properties:

```csharp
public class ValidDiscount : BusinessRule
{
    private IPropertyInfo _subtotalProperty;
    private IPropertyInfo _discountPercentProperty;
    private IPropertyInfo _discountAmountProperty;
    private IPropertyInfo _totalProperty;

    public ValidDiscount(
        IPropertyInfo subtotalProperty,
        IPropertyInfo discountPercentProperty,
        IPropertyInfo discountAmountProperty,
        IPropertyInfo totalProperty)
        : base(null)  // Object-level
    {
        _subtotalProperty = subtotalProperty;
        _discountPercentProperty = discountPercentProperty;
        _discountAmountProperty = discountAmountProperty;
        _totalProperty = totalProperty;

        InputProperties.Add(subtotalProperty);
        InputProperties.Add(discountPercentProperty);
        InputProperties.Add(discountAmountProperty);
        InputProperties.Add(totalProperty);
    }

    protected override void Execute(IRuleContext context)
    {
        decimal subtotal = (decimal)context.InputPropertyValues[_subtotalProperty];
        decimal discountPercent = (decimal)context.InputPropertyValues[_discountPercentProperty];
        decimal discountAmount = (decimal)context.InputPropertyValues[_discountAmountProperty];
        decimal total = (decimal)context.InputPropertyValues[_totalProperty];

        // Verify discount calculations are consistent
        decimal expectedDiscount = subtotal * (discountPercent / 100);
        decimal expectedTotal = subtotal - discountAmount;

        if (Math.Abs(discountAmount - expectedDiscount) > 0.01m)
        {
            context.AddErrorResult($"Discount amount ${discountAmount} doesn't match discount percent {discountPercent}%");
        }

        if (Math.Abs(total - expectedTotal) > 0.01m)
        {
            context.AddErrorResult($"Total ${total} is incorrect. Expected ${expectedTotal}");
        }
    }
}
```

## Object-Level Authorization Rules

Object-level authorization controls who can perform operations on entire business objects.

### Authorization for Data Portal Operations

Control who can create, fetch, update, or delete objects:

```csharp
public class RequiresManagerRole : AuthorizationRule
{
    public RequiresManagerRole(AuthorizationActions action)
        : base(action)  // No element - applies to entire object
    {
    }

    protected override void Execute(IAuthorizationContext context)
    {
        var user = context.ApplicationContext.User;

        if (!user.IsInRole("Manager") && !user.IsInRole("Admin"))
        {
            context.HasPermission = false;
        }
        else
        {
            context.HasPermission = true;
        }
    }
}
```

**Usage:**

```csharp
// Per-type rules: register in [ObjectAuthorizationRules], not AddBusinessRules.
// AddBusinessRules runs only when the first instance is created, so until then
// HasPermission(..., typeof(Order)) and the data portal find no rule and allow everyone.
[ObjectAuthorizationRules]
public static void AddObjectAuthorizationRules(IAddObjectAuthorizationRulesContext context)
{
    Csla.Rules.BusinessRules.AddRule(typeof(Order), new RequiresManagerRole(AuthorizationActions.CreateObject));
    Csla.Rules.BusinessRules.AddRule(typeof(Order), new RequiresManagerRole(AuthorizationActions.DeleteObject));

    // Anyone can fetch (no rule = allowed)
    // Property-level rules (in AddBusinessRules) control who can edit specific fields
}
```

### Static Object Authorization

Use the `[ObjectAuthorizationRules]` attribute for type-level authorization:

```csharp
[ObjectAuthorizationRules]
public static void AddObjectAuthorizationRules(IAddObjectAuthorizationRulesContext context)
{
    // Only Admin users can create Order objects
    Csla.Rules.BusinessRules.AddRule(typeof(Order),
        new IsInRole(AuthorizationActions.CreateObject, "Admin"));

    // Only Admin and Manager users can delete Order objects
    Csla.Rules.BusinessRules.AddRule(typeof(Order),
        new IsInRole(AuthorizationActions.DeleteObject, "Admin", "Manager"));

    // Anyone can fetch orders (no rule = allowed)

    // State-based edit authorization is also a per-type rule registered here (see below)
}
```

**Async object authorization rules** (`AuthorizationRuleAsync` / `IAuthorizationRuleAsync`): evaluate them with `await BusinessRules.HasPermissionAsync(applicationContext, AuthorizationActions.CreateObject, typeof(Order), ct)` (the `CancellationToken` is required; pass `CancellationToken.None` if you have none). In CSLA 10 the synchronous checks (`BusinessRules.HasPermission`, `IsSavable`, view model `Can*Object` properties) throw `ArgumentOutOfRangeException` for an async rule, so use sync rules for per-type permissions there.

> **CSLA 11:** Async per-type rules work in `IsSavable` and in the XAML and Blazor view models. `BusinessRules.HasPermission` runs an async rule whose task completes synchronously, and throws `InvalidOperationException` (use `HasPermissionAsync`) if it is still running. Reading `IsSavable` while an async `CreateObject`/`EditObject`/`DeleteObject` rule runs marks the object busy and returns `false`; `await obj.WaitForIdle()` before reading it again or saving (saving while busy throws). View model permission properties (`CanCreateObject`, `CanEditObject`, ...) start `false` and raise `PropertyChanged` when the rule completes. See `BusinessRulesAuthorization.md`.

### State-Based Object Authorization

Authorization based on object state and user identity:

```csharp
public class CanEditOrder : AuthorizationRule
{
    private IPropertyInfo _ownerIdProperty;
    private IPropertyInfo _statusProperty;

    public CanEditOrder(IPropertyInfo ownerIdProperty, IPropertyInfo statusProperty)
        : base(AuthorizationActions.EditObject)
    {
        _ownerIdProperty = ownerIdProperty;
        _statusProperty = statusProperty;

        CacheResult = false;  // Re-evaluate each time
    }

    protected override void Execute(IAuthorizationContext context)
    {
        var principal = context.ApplicationContext.Principal;

        // Type-only checks (HasPermission(..., typeof(Order)), vm.CanEditObject)
        // have no object: Target is null, so only Admin passes
        if (context.Target is null)
        {
            context.HasPermission = principal.IsInRole("Admin");
            return;
        }

        // Get object state
        int ownerId = (int)ReadProperty(context.Target, _ownerIdProperty);
        string status = (string)ReadProperty(context.Target, _statusProperty);

        // Get current user
        var userIdClaim = principal.Claims.FirstOrDefault(c => c.Type == "UserId");

        if (userIdClaim == null)
        {
            context.HasPermission = false;
            return;
        }

        int currentUserId = int.Parse(userIdClaim.Value);

        // Business rules:
        // 1. Admins can edit any order
        // 2. Owners can edit their own orders if status is "Draft" or "Pending"
        // 3. No one can edit "Completed" or "Cancelled" orders

        if (status == "Completed" || status == "Cancelled")
        {
            // Only admins can edit completed/cancelled orders
            context.HasPermission = principal.IsInRole("Admin");
        }
        else if (ownerId == currentUserId)
        {
            // Owner can edit their own draft/pending orders
            context.HasPermission = true;
        }
        else
        {
            // Others need admin role
            context.HasPermission = principal.IsInRole("Admin");
        }
    }
}
```

**Usage:**

```csharp
// Per-type rule, even though it reads object state: register it in
// [ObjectAuthorizationRules], not AddBusinessRules (which runs only after
// the first Order instance exists, leaving earlier checks with no rule)
[ObjectAuthorizationRules]
public static void AddObjectAuthorizationRules(IAddObjectAuthorizationRulesContext context)
{
    Csla.Rules.BusinessRules.AddRule(typeof(Order),
        new CanEditOrder(OwnerIdProperty, StatusProperty));
}
```

The object state is available only when the check has an object: `IsSavable` on an existing `Order`, or `BusinessRules.HasPermission(applicationContext, AuthorizationActions.EditObject, order)`. Type-only checks (`HasPermission(..., typeof(Order))`, the view model `CanEditObject`) have `context.Target == null`, so the rule handles that case first.

## Triggering Object-Level Rules

### Manual Trigger

Object-level rules run when `BusinessRules.CheckRulesAsync()` (preferred) or `BusinessRules.CheckRules()` is called:

```csharp
[Create]
private async Task Create()
{
    LoadProperty(StatusProperty, "Draft");
    LoadProperty(CreatedDateProperty, DateTime.UtcNow);

    // Runs all rules, including object-level
    await BusinessRules.CheckRulesAsync();
}
```

### Running Object-Level Rules When a Property Changes

Setting a property runs the rules for that property, not the object-level rules, even when the property is in an object-level rule's `InputProperties`. `Dependency` can't change that: it links a property to other properties, never to the object.

```csharp
// Wrong: throws ArgumentNullException when the rule is created
BusinessRules.AddRule(new Dependency(StartDateProperty, null));

// Wrong: throws NullReferenceException when StartDate is set
BusinessRules.AddRule(new Dependency(StartDateProperty, (IPropertyInfo)null));
```

**Right: override `CheckPropertyRules` in the business class and call `CheckObjectRules()`:**

```csharp
protected override void AddBusinessRules()
{
    base.AddBusinessRules();
    BusinessRules.AddRule(new ValidDateRange(StartDateProperty, EndDateProperty));
}

protected override void CheckPropertyRules(IPropertyInfo property)
{
    base.CheckPropertyRules(property);  // property-level rules first
    CheckObjectRules();                 // then every object-level rule
}
```

- Call the protected `CheckObjectRules()` method of the business object, not `BusinessRules.CheckObjectRules()`. The protected method also raises `PropertyChanged`, so the UI refreshes `IsValid` and `IsSavable`.
- This runs **all** object-level rules every time any property is set. Keep object-level rules fast and synchronous.
- Don't call `CheckObjectRules()` only for the properties the rule reads. If another rule changes `StartDate` with `context.AddOutValue`, `CheckPropertyRules` is called for the property the user set, not for `StartDate`.
- A synchronous rule's output values are set before `CheckObjectRules()` runs. An async rule's output values are not: object-level rules don't run again when an async rule completes. Use property-level rules in that case.

**Alternative: use property-level rules.** If the error can be shown next to a field, give the rule a primary property. CSLA then runs it automatically, with no override and no `Dependency` rule:

```csharp
public class ValidDateRange : BusinessRule
{
    private IPropertyInfo _startDateProperty;
    private IPropertyInfo _endDateProperty;

    public ValidDateRange(IPropertyInfo primaryProperty, IPropertyInfo startDateProperty, IPropertyInfo endDateProperty)
        : base(primaryProperty)  // property-level rule
    {
        _startDateProperty = startDateProperty;
        _endDateProperty = endDateProperty;

        InputProperties.Add(startDateProperty);
        InputProperties.Add(endDateProperty);
    }

    protected override void Execute(IRuleContext context)
    {
        DateTime startDate = (DateTime)context.InputPropertyValues[_startDateProperty];
        DateTime endDate = (DateTime)context.InputPropertyValues[_endDateProperty];

        if (startDate > endDate)
            context.AddErrorResult("Start date must be before end date");
    }
}
```

```csharp
// Runs when EndDate is set, and when StartDate is set because StartDate is an input property
BusinessRules.AddRule(new ValidDateRange(EndDateProperty, StartDateProperty, EndDateProperty));

// Add this only if another rule sets StartDate with AddOutValue: that runs the rules
// whose primary property is StartDate, not the rules that use it as an input.
// The error can then be listed for both properties.
BusinessRules.AddRule(new ValidDateRange(StartDateProperty, StartDateProperty, EndDateProperty));
```

The rule that sets `StartDate` must also list it in its `AffectedProperties`.

## Displaying Object-Level Errors

Object-level broken rules aren't associated with a specific property:

```csharp
// Check for object-level errors
if (!myObject.IsValid)
{
    var objectErrors = myObject.BrokenRulesCollection
        .Where(r => r.Property == null || string.IsNullOrEmpty(r.Property))
        .Select(r => r.Description);

    foreach (var error in objectErrors)
    {
        Console.WriteLine($"Object Error: {error}");
    }
}
```

**In UI (example for Blazor):**

```razor
@if (!Model.IsValid)
{
    <div class="alert alert-danger">
        <h5>Validation Errors:</h5>
        <ul>
            @foreach (var rule in Model.BrokenRulesCollection.Where(r => string.IsNullOrEmpty(r.Property)))
            {
                <li>@rule.Description</li>
            }
        </ul>
    </div>
}
```

## Common Patterns

### Pattern 1: Required Combination

At least one of multiple fields must have a value:

```csharp
public class RequireOneOf : BusinessRule
{
    private IPropertyInfo[] _properties;

    public RequireOneOf(params IPropertyInfo[] properties)
        : base(null)  // Object-level
    {
        _properties = properties;
        foreach (var prop in properties)
        {
            InputProperties.Add(prop);
        }
    }

    protected override void Execute(IRuleContext context)
    {
        bool hasValue = _properties.Any(prop =>
        {
            var value = context.InputPropertyValues[prop];
            return value != null && !string.IsNullOrWhiteSpace(value.ToString());
        });

        if (!hasValue)
        {
            var names = string.Join(", ", _properties.Select(p => p.FriendlyName));
            context.AddErrorResult($"At least one of the following is required: {names}");
        }
    }
}
```

### Pattern 2: Mutually Exclusive Fields

Only one of multiple fields can have a value:

```csharp
public class MutuallyExclusive : BusinessRule
{
    private IPropertyInfo[] _properties;

    public MutuallyExclusive(params IPropertyInfo[] properties)
        : base(null)
    {
        _properties = properties;
        foreach (var prop in properties)
        {
            InputProperties.Add(prop);
        }
    }

    protected override void Execute(IRuleContext context)
    {
        int countWithValues = _properties.Count(prop =>
        {
            var value = context.InputPropertyValues[prop];
            return value != null && !string.IsNullOrWhiteSpace(value.ToString());
        });

        if (countWithValues > 1)
        {
            var names = string.Join(", ", _properties.Select(p => p.FriendlyName));
            context.AddErrorResult($"Only one of the following can have a value: {names}");
        }
    }
}
```

### Pattern 3: Workflow State Validation

Validate object state transitions. By the time a rule runs, the property already holds the new value, and the object doesn't keep the old one: `ReadProperty(target, StatusProperty)` and `context.InputPropertyValues[StatusProperty]` return the same value. Keep the last saved status in a second property and compare the two:

```csharp
public class ValidStatusTransition : BusinessRule
{
    private static readonly Dictionary<string, string[]> _validTransitions = new()
    {
        { "Draft", new[] { "Pending", "Cancelled" } },
        { "Pending", new[] { "Approved", "Rejected", "Cancelled" } },
        { "Approved", new[] { "Completed", "Cancelled" } },
        { "Rejected", new[] { "Draft" } },
        { "Completed", Array.Empty<string>() },  // Final state
        { "Cancelled", Array.Empty<string>() }   // Final state
    };

    private IPropertyInfo _originalStatusProperty;
    private IPropertyInfo _statusProperty;

    public ValidStatusTransition(IPropertyInfo originalStatusProperty, IPropertyInfo statusProperty)
        : base(null)  // Object-level
    {
        _originalStatusProperty = originalStatusProperty;
        _statusProperty = statusProperty;

        InputProperties.Add(originalStatusProperty);
        InputProperties.Add(statusProperty);
    }

    protected override void Execute(IRuleContext context)
    {
        string oldStatus = (string)context.InputPropertyValues[_originalStatusProperty];
        string newStatus = (string)context.InputPropertyValues[_statusProperty];

        if (oldStatus == newStatus)
            return;

        if (!_validTransitions.TryGetValue(oldStatus, out var allowed))
        {
            context.AddErrorResult($"Invalid current status: {oldStatus}");
            return;
        }

        if (!allowed.Contains(newStatus))
        {
            context.AddErrorResult($"Cannot transition from {oldStatus} to {newStatus}");
        }
    }
}
```

**Usage:** load `OriginalStatus` with the same value as `Status` in every operation that creates, fetches or saves the object:

```csharp
// The status as last saved; not shown in the UI and never set by it
public static readonly PropertyInfo<string> OriginalStatusProperty = RegisterProperty<string>(nameof(OriginalStatus));
private string OriginalStatus => ReadProperty(OriginalStatusProperty);

public static readonly PropertyInfo<string> StatusProperty = RegisterProperty<string>(nameof(Status));
public string Status
{
    get => GetProperty(StatusProperty);
    set => SetProperty(StatusProperty, value);
}

protected override void AddBusinessRules()
{
    base.AddBusinessRules();
    BusinessRules.AddRule(new ValidStatusTransition(OriginalStatusProperty, StatusProperty));
}

// Setting a property doesn't run object-level rules, so run them here
protected override void CheckPropertyRules(IPropertyInfo property)
{
    base.CheckPropertyRules(property);
    CheckObjectRules();
}

[Create]
private async Task Create()
{
    LoadProperty(StatusProperty, "Draft");
    LoadProperty(OriginalStatusProperty, "Draft");
    await BusinessRules.CheckRulesAsync();
}

[Fetch]
private async Task Fetch(int id, [Inject] IOrderDal dal)
{
    var data = await dal.GetAsync(id);
    LoadProperty(StatusProperty, data.Status);
    LoadProperty(OriginalStatusProperty, data.Status);
    await BusinessRules.CheckRulesAsync();
}

[Update]
private async Task Update([Inject] IOrderDal dal)
{
    await dal.UpdateStatusAsync(ReadProperty(StatusProperty));

    // Saved: the next change starts from this status. Do the same in [Insert].
    LoadProperty(OriginalStatusProperty, ReadProperty(StatusProperty));
}
```

## Best Practices

1. **Use object-level rules for validation that belongs to no single field** - If the error can be shown next to a field, use a property-level rule that lists the other properties in `InputProperties`
2. **Run object-level rules on property changes** - Override `CheckPropertyRules` and call `CheckObjectRules()`; `Dependency(property, null)` throws
3. **Display object-level errors prominently** - They're not tied to a specific field in the UI
4. **Use for complex authorization** - Object-level authorization can check multiple properties and object state
5. **Keep rules focused** - Even object-level rules should have a single responsibility
6. **Consider performance** - Object-level rules with many input properties can be expensive
7. **Test edge cases** - Verify rules work when properties are null or have default values
8. **Document business logic** - Object-level rules often encode complex business rules

## Notes

- Object-level rules have `PrimaryProperty == null`
- Object-level errors appear in `BrokenRulesCollection` with an empty or null `Property` value
- Object-level rules run on `CheckRules()`, `CheckRulesAsync()` and `CheckObjectRules()`, not when a property is set; override `CheckPropertyRules` to run them then
- Object-level authorization rules control Create, Get, Edit, and Delete operations
- Register every `CreateObject`/`GetObject`/`EditObject`/`DeleteObject` rule in `[ObjectAuthorizationRules]` (or a static `AddObjectAuthorizationRules` method); CSLA loads these before any instance exists
- Object-level authorization rules added in `AddBusinessRules` don't exist until the first instance of the type is created, so earlier checks find no rule and allow the action

## See Also

- [BusinessRules.md](BusinessRules.md) - Overview of the business rules system
- [BusinessRulesValidation.md](BusinessRulesValidation.md) - Property-level validation rules
- [BusinessRulesAuthorization.md](BusinessRulesAuthorization.md) - Authorization rules
- [BusinessRulesContext.md](BusinessRulesContext.md) - Rule context and execution flags
- [BusinessRulesPriority.md](BusinessRulesPriority.md) - Rule priorities and execution order
