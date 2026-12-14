# UI Authorization: Reading Business-Layer Authorization Rules

Authorization rules live in the business object (see `BusinessRulesAuthorization.md`). UI code **asks** CSLA whether the current user may read, write, run, create, fetch, edit or delete, and shows, hides, enables or disables controls from the answer. This applies to CSLA 9, 10 and 11; version differences are marked.

## Rules

1. **Never repeat authorization logic in the UI.** Don't call `User.IsInRole(...)` or read claims to decide what a control shows. Ask the business object or `BusinessRules`, so the rule has one owner.
2. **Hide or disable before the user acts.** A denied property **read returns the property's default value** (`0`, `null`, `""`) without an error. A denied property **write throws `System.Security.SecurityException`**. A denied method throws whatever the method throws (usually `SecurityException` from `CanExecuteMethod(method, true)`).
3. **Use the right API for the question:**

   | Question | API | Actions |
   | --- | --- | --- |
   | Can the user read/write this property, or run this method, on **this object**? | `Csla.Security.IAuthorizeReadWrite` on the instance | `ReadProperty`, `WriteProperty`, `ExecuteMethod` |
   | Can the user create/fetch/edit/delete objects of **this type**, or run **this command** (`EditObject`)? | `Csla.Rules.BusinessRules.HasPermission` / `HasPermissionAsync` | `CreateObject`, `GetObject`, `EditObject`, `DeleteObject` |

4. **Prefer your UI technology's helper** (table below). The helpers call the same APIs and re-evaluate when the object changes.
5. **Re-check after the user or the object changes:** after login/logout, after `SaveAsync` returns a new instance, and after a property that a `CacheResult = false` rule depends on changes. The helpers do this when they're notified; code you write yourself must do it.

## Helper for Each UI Technology

| UI technology | Property / method (instance) | Object (per type) | Details in |
| --- | --- | --- | --- |
| Blazor | `vm.GetPropertyInfo(() => vm.Model.X).CanRead` / `.CanWrite` | `ViewModel<T>.CanCreateObject`, `CanGetObject`, `CanEditObject`, `CanDeleteObject`; `[HasPermission(action, typeof(T))]` on a page | `BlazorDataBinding.md` |
| WPF | `csla:PropertyInfo` or `csla:PropertyStatus` (`CanRead`, `CanWrite`) | `ViewModelBase<T>.Can*Object`; `csla:ObjectStatus` | `WpfConfiguration.md` |
| MAUI | `csla:PropertyInfo` with `Path` | `ViewModelBase<T>.Can*Object` | `MauiConfiguration.md` |
| Avalonia (CSLA 10+) | `csla:PropertyInfo` with `Path` | `ViewModelBase<T>.Can*Object` | `AvaloniaConfiguration.md` |
| Windows Forms | `Csla.Windows.ReadWriteAuthorization` extender | `BusinessRules.HasPermission`; CSLA 11: `Csla.Mvvm.ViewModel<T>.Can*Object` | `WinFormsConfiguration.md` |
| ASP.NET Core MVC | `Model.CanReadProperty(...)` in the view; `Html.HasPermission(action, Model, member, ...)` | `Html.HasPermission(action, typeof(T), ...)`; `CslaPermissionRequirement` policy | `AspNetCoreConfiguration.md` |
| Razor Pages | `GetPropertyInfo("X").CanRead` / `.CanWrite` on `PageModel<T>` | `CanCreateItem()`, `CanGetItem()`, `CanEditItem()`, `CanDeleteItem()` | `AspNetCoreConfiguration.md` |
| Anything else (custom controls, services, console) | `IAuthorizeReadWrite` | `BusinessRules.HasPermission` / `HasPermissionAsync` | This document |

## IAuthorizeReadWrite

```csharp
namespace Csla.Security
{
  public interface IAuthorizeReadWrite
  {
    bool CanWriteProperty(string propertyName);
    bool CanWriteProperty(Csla.Core.IPropertyInfo property);
    bool CanReadProperty(string propertyName);
    bool CanReadProperty(Csla.Core.IPropertyInfo property);
    bool CanExecuteMethod(string methodName);
    bool CanExecuteMethod(Csla.Core.IMemberInfo method);
  }
}
```

- Implemented by `BusinessBase<T>` and `ReadOnlyBase<T>` (and their interfaces `IBusinessBase`, `IReadOnlyBase`).
- `ReadOnlyBase<T>` implements `CanWriteProperty` explicitly and always returns `false`.
- **Not** implemented by collections (`BusinessListBase`, `ReadOnlyListBase`, `DynamicListBase`, ...) or `CommandBase`. Check each item for property rules, and use the per-type check for the collection.
- `BusinessBase<T>` also has public `CanReadProperty(IPropertyInfo, bool throwOnFalse)`, `CanWriteProperty(IPropertyInfo, bool throwOnFalse)` and `CanExecuteMethod(IMemberInfo, bool throwOnFalse)`. Pass `true` to throw `SecurityException` instead of returning `false`.

### Typed object: call the methods directly

```csharp
// PersonEdit : BusinessBase<PersonEdit>; SalaryProperty is its registered (or generated) property
salaryTextBox.Visible = person.CanReadProperty(PersonEdit.SalaryProperty);
salaryTextBox.ReadOnly = !person.CanWriteProperty(PersonEdit.SalaryProperty);
approveButton.Enabled = order.CanExecuteMethod(Order.ApproveMethod); // Csla.MethodInfo from RegisterMethod
```

### Object of unknown type: cast to the interface

Write reusable UI code (custom controls, grid column builders, form generators) against `IAuthorizeReadWrite`, not against a specific business class:

```csharp
using Csla.Security;

// Pass registered names via nameof(...): an unknown name returns true (fails open)
public static class UiAuthorization
{
    public static bool CanShow(object? model, string propertyName) =>
        model is IAuthorizeReadWrite auth && auth.CanReadProperty(propertyName);

    public static bool CanEdit(object? model, string propertyName) =>
        model is IAuthorizeReadWrite auth && auth.CanWriteProperty(propertyName);

    public static bool CanRun(object? model, string methodName) =>
        model is IAuthorizeReadWrite auth && auth.CanExecuteMethod(methodName);
}
```

A string name must match the registered property name or method name. **An unknown name fails open:** a misspelled or unregistered property name (`"Salery"`, a column caption) returns `true`, with only a `Trace.TraceError`. Always pass `nameof(PersonEdit.Salary)` / `nameof(Order.Approve)`, or use the typed overloads (`PersonEdit.SalaryProperty`, `Order.ApproveMethod`) when you know the type. A registered name with no rule also returns `true`.

## Per-Type Checks

```csharp
using Csla;
using Csla.Rules;

public class PersonListPresenter(ApplicationContext applicationContext)
{
    // Synchronous: use when every per-type rule for PersonEdit is synchronous
    public bool CanAdd =>
        BusinessRules.HasPermission(applicationContext, AuthorizationActions.CreateObject, typeof(PersonEdit));

    // Asynchronous: works with sync and async rules
    public Task<bool> CanDeleteAsync(CancellationToken ct) =>
        BusinessRules.HasPermissionAsync(applicationContext, AuthorizationActions.DeleteObject, typeof(PersonEdit), ct);
}
```

- Overloads take the type, the type plus criteria (`object?[]`), the type plus a rule set name, or an object instance (`HasPermission(applicationContext, action, obj)` uses `obj.GetType()` and gives the rule `context.Target`).
- `HasPermission` with `ReadProperty`, `WriteProperty` or `ExecuteMethod` throws `ArgumentOutOfRangeException`; those actions need an instance and `IAuthorizeReadWrite`.
- No rule for the action means `true`.
- Get the `ApplicationContext` by injecting it. Don't create one yourself.

## Async Authorization Rules in the UI

Every UI helper for **property and method** authorization calls the synchronous `CanReadProperty` / `CanWriteProperty` / `CanExecuteMethod`. Keep property and method authorization rules synchronous (`AuthorizationRule`, not `AuthorizationRuleAsync`) when a UI reads them:

- CSLA 10 and earlier: a synchronous check that finds an async rule throws `ArgumentOutOfRangeException`.
- CSLA 11: a synchronous check runs an async rule only if its task completes synchronously; if the rule is still running it throws `InvalidOperationException` telling you to use `HasPermissionAsync`.

**Per-type** rules can be async in CSLA 11 if the UI uses `HasPermissionAsync`:

| Helper | Per-type check | Async per-type rule |
| --- | --- | --- |
| Blazor `ViewModel<T>.Can*Object` | CSLA 11: `HasPermissionAsync`; CSLA 9/10: `HasPermission` | CSLA 11: supported (`RefreshAsync` awaits it). CSLA 9/10: throws |
| XAML `ViewModelBase<T>.Can*Object`, WPF `ObjectStatus` | CSLA 11: `HasPermissionAsync`; CSLA 9/10: `HasPermission` | CSLA 11: supported (starts `false`, raises `PropertyChanged` when done). CSLA 9/10: throws |
| Blazor `[HasPermission]`, MVC `CslaPermissionRequirement` | `HasPermissionAsync` | Supported |
| MVC `Html.HasPermission(..., typeof(T), ...)` | `HasPermission` | Throws while running: keep the rule sync or check `HasPermissionAsync` in the controller |
| Razor Pages `PageModel<T>.Can*Item()` | `HasPermission` | Throws while running: keep the rule sync or call `HasPermissionAsync` in the handler |
| `IsSavable` | CSLA 11: async-aware (object busy until done) | See `BusinessRulesAuthorization.md` |

## Common Mistakes

**Duplicating the rule in the UI**

```csharp
// WRONG: the UI owns a copy of the rule, which drifts from the business object
salaryTextBox.ReadOnly = !User.IsInRole("HR");

// RIGHT: ask the object
salaryTextBox.ReadOnly = !person.CanWriteProperty(PersonEdit.SalaryProperty);
```

**Relying on the exception instead of disabling the control**

```csharp
// WRONG: the user types a value, then gets an error
try { person.Salary = newSalary; }
catch (System.Security.SecurityException) { ShowError("Not allowed"); }

// RIGHT: the control is disabled, so the setter never runs for an unauthorized user
salaryTextBox.Enabled = person.CanWriteProperty(PersonEdit.SalaryProperty);
```

**Showing a property without checking read access**

```csharp
// WRONG: shows 0 for a user who can't read Salary, as if the salary were 0
salaryLabel.Text = person.Salary.ToString("C");

// RIGHT
salaryLabel.Visible = person.CanReadProperty(PersonEdit.SalaryProperty);
if (salaryLabel.Visible)
    salaryLabel.Text = person.Salary.ToString("C");
```

**Using a per-type check for a property**

```csharp
// WRONG: throws ArgumentOutOfRangeException (property actions need an instance)
BusinessRules.HasPermission(applicationContext, AuthorizationActions.WriteProperty, typeof(PersonEdit));

// RIGHT
person.CanWriteProperty(PersonEdit.SalaryProperty);
```

**Using `CanEditObject` to decide whether one field is editable**

`CanEditObject` is the per-type `EditObject` rule (may the user save objects of this type?). A field can still be read-only because of its own `WriteProperty` rule. Use `CanEditObject` / `CanSave` for the Save button, and `CanWrite` / `CanWriteProperty` for each field.

**Calling `CanWriteProperty` on a collection**

Collections don't implement `IAuthorizeReadWrite` (CS1061 on a typed list, `false` from an `is IAuthorizeReadWrite` test). Check property rules on each child, and use `HasPermission(..., AuthorizationActions.EditObject, typeof(TheList))` for the list itself.

**Stale UI after login, logout or save**

The business object caches each property/method result (unless the rule sets `CacheResult = false`) and clears its cache when `ApplicationContext.User` changes, but controls don't re-ask on their own. `SaveAsync` also returns a new object. Re-run your checks after the principal changes or after you replace the object. In Windows Forms, call `ReadWriteAuthorization.ResetControlAuthorization()` again.

## See Also

- `BusinessRulesAuthorization.md` - Defining authorization rules
- `BlazorDataBinding.md` - Blazor `GetPropertyInfo`, `ViewModel<T>` permissions and `[HasPermission]`
- `WpfConfiguration.md`, `MauiConfiguration.md`, `AvaloniaConfiguration.md` - XAML `PropertyInfo`, `PropertyStatus`, `ObjectStatus`
- `WinFormsConfiguration.md` - `ReadWriteAuthorization`
- `AspNetCoreConfiguration.md` - MVC `Html.HasPermission`, `CslaPermissionRequirement`, Razor Pages `PageModel<T>`
- `v11/ViewModels.md` - CSLA 11 view model permission properties
