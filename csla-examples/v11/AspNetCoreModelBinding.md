# ASP.NET Core Model Binding (CslaModelBinder)

This document applies to CSLA 11. It describes how `CslaModelBinder` binds posted form values to editable CSLA business objects in ASP.NET Core MVC and Razor Pages, including child objects and child lists at any depth.

## Summary for code generation

* `AddAspNetCore()` registers `CslaModelBinder` for editable business objects and editable lists. No other setup.
* The binder binds the **whole object graph**: root properties, editable child objects and editable child lists, nested to any depth (`Children[0].GrandChildren[1].Name`).
* **Creating** an object: take it as an action parameter. Every object the binder creates is new (`IsNew == true`).
* **Editing** an object: fetch it, then call `TryUpdateModelAsync(obj)`. The binder updates that object in place and sets only the posted values.
* The binder honors `[BindNever]`, `[Bind]` and the `TryUpdateModelAsync` include list.
* The binder waits for async business rules anywhere in the graph before it returns, so `IsValid`/`IsSavable` are final in your action.
* Posting a list never removes items. Remove items in controller code.
* The binder binds **only properties with a public setter**. Properties with a `private`, `protected` or `init` setter, get-only properties and registered properties with no public property are never bound. A key such as `Id { get; private set; }` posted in a hidden field is **not** bound: take the key from the route, fetch (or create) the object, then call `TryUpdateModelAsync`.
* Values go through the property setter, so authorization rules and setter logic run. A rejected value (write denied, setter throws, value can't be converted, posted null for a not-null non-`string` property) is **not stored**, and a ModelState error is added under the field's name. Check `ModelState.IsValid` (or the result of `TryUpdateModelAsync`) **and** `IsValid` before saving.
* Fields listed in `__Invariant` by the tag helpers (`<input type="number">`) are parsed with the invariant culture; other fields use the current culture.

## Setup

```csharp
builder.Services.AddControllersWithViews();   // or AddRazorPages()
builder.Services.AddCsla(o => o.AddAspNetCore());
```

## Render the graph with indexed field names

Use loops with `for` (not `foreach`) so the tag helpers generate indexed names:

```html
@model OrderEdit

<form asp-action="Edit" asp-route-id="@Model.Id" method="post">
  <input asp-for="CustomerName" />
  <input asp-for="ShippingAddress.Street" />
  <input asp-for="ShippingAddress.City" />

  @for (var i = 0; i < Model.LineItems.Count; i++)
  {
    <input asp-for="LineItems[i].ProductId" />
    <input asp-for="LineItems[i].Quantity" />
    @for (var j = 0; j < Model.LineItems[i].Discounts.Count; j++)
    {
      <input asp-for="LineItems[i].Discounts[j].Percent" />
    }
  }
  <button type="submit">Save</button>
</form>
```

## Create: bind to an action parameter

```csharp
[HttpPost]
public async Task<IActionResult> Create(OrderEdit order)
{
    if (!ModelState.IsValid || !order.IsValid)
        return View(order);

    order = await order.SaveAsync();
    return RedirectToAction(nameof(Details), new { id = order.Id });
}
```

All objects in a graph bound this way are new, including children, so they save as inserts. Don't use this for editing existing data.

## Edit: fetch, then `TryUpdateModelAsync`

```csharp
public class OrderController(IDataPortal<OrderEdit> orderPortal) : Controller
{
    [HttpPost]
    public async Task<IActionResult> Edit(int id)
    {
        var order = await orderPortal.FetchAsync(id);
        if (await TryUpdateModelAsync(order) && order.IsValid)
        {
            order = await order.SaveAsync();
            return RedirectToAction(nameof(Index));
        }
        return View(order);
    }
}
```

When binding into an existing object, the binder:

* updates the existing root, children and list items in place, so they keep their state and save as updates;
* sets only values that were posted; properties and children with no posted fields are left alone (not set to `null`);
* adds a new child item for a posted list index past the end of the list (unless the list's `AllowNew` is `false`, in which case extra items are ignored).

Razor Pages works the same way:

```csharp
public class EditModel(IDataPortal<OrderEdit> orderPortal) : PageModel
{
    public OrderEdit Order { get; set; } = default!;

    public async Task<IActionResult> OnPostAsync(int id)
    {
        Order = await orderPortal.FetchAsync(id);
        if (!await TryUpdateModelAsync(Order, nameof(Order)) || !Order.IsValid)
            return Page();

        Order = await Order.SaveAsync();
        return RedirectToPage("Index");
    }
}
```

## Keys and other properties without a public setter

The binder never sets a property that has no public setter. A key with a `private` setter, rendered in a hidden field, keeps its default value after binding, and an object bound to an action parameter is new, so saving it inserts a new row instead of updating. Binding the key from the form would also let a user post another object's key and overwrite that object.

```csharp
// Wrong: Id has a private setter, so the posted hidden Id is ignored;
// person.Id is 0 and person.IsNew is true
[HttpPost]
public async Task<IActionResult> Edit(PersonEdit person)
{
    person = await person.SaveAsync();
    return RedirectToAction(nameof(Index));
}

// Right: the key comes from the route; bind the posted fields into the fetched object
// (personPortal is an injected IDataPortal<PersonEdit>)
[HttpPost]
public async Task<IActionResult> Edit(int id)
{
    var person = await personPortal.FetchAsync(id);
    if (await TryUpdateModelAsync(person) && person.IsValid)
    {
        person = await person.SaveAsync();
        return RedirectToAction(nameof(Index));
    }
    return View(person);
}
```

With a `Csla.AspNetCore.RazorPages.PageModel<T>` (its `Item` property is `[BindProperty]`), load the object the route names, clear the ModelState from the automatic binding of `Item`, then bind into it. `SaveAsync()` returns `false` when ModelState has errors, the object is invalid, or the save throws; it reports a property's broken rule under the `Item.<Property>` key, so `asp-validation-for` shows it and a `ModelOnly` validation summary doesn't repeat it:

```csharp
public class EditModel(ApplicationContext applicationContext, IDataPortal<PersonEdit> portal)
    : Csla.AspNetCore.RazorPages.PageModel<PersonEdit>(applicationContext)
{
    public async Task OnGet(int id)
        => Item = id == -1 ? await portal.CreateAsync() : await portal.FetchAsync(id);

    public async Task<IActionResult> OnPost(int id)
    {
        Item = id == -1 ? await portal.CreateAsync() : await portal.FetchAsync(id);
        ModelState.Clear();
        if (await TryUpdateModelAsync(Item, nameof(Item)) && await SaveAsync())
            return RedirectToPage(new { id = Item.Id });
        return Page();
    }
}
```

With `Csla.Web.Mvc.Controller` you can instead bind to a parameter and set the key with the controller's `LoadProperty`, then force an update. `SaveObjectAsync` doesn't check ModelState, so check it yourself:

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<ActionResult> Edit(int id, PersonEdit person)
{
    LoadProperty(person, PersonEdit.IdProperty, id);
    if (ModelState.IsValid && await SaveObjectAsync(person, forceUpdate: true))
        return RedirectToAction(nameof(Index));
    return View(person);
}
```

To bind a property from the form, give it a public setter; otherwise set it in controller code.

## Rejected values become ModelState errors

The binder sets each posted value through the property setter. When the value is rejected, it isn't stored (a value written before the setter failed is restored), the posted value is kept in ModelState so the form shows it again, and an error is added under the field's name:

| Cause | ModelState message (resource in `Csla.Properties.Resources`) |
|---|---|
| Write authorization denied | `PropertySetNotAllowed` |
| Setter throws `ArgumentException` or `ValidationException` | `ModelBinderPropertySetFailed` ("The value for {0} was not accepted: {1}") |
| Setter throws any other exception | `ModelBinderPropertyValueNotAccepted` ("The value for {0} was not accepted.") |
| Value can't be converted to the property type (`abc` for an `int`) | `ModelBinderPropertyValueNotAccepted` (no exception is thrown) |
| Posted value converts to `null` for a not-null property of a non-`string` type | `ModelBinderPropertySetFailed` (the setter throws `ArgumentNullException`) |

* A property the user can't write, posted back with its **current** value (a `readonly` or hidden input), isn't an error if the user can read it. If the user can't read it either, any posted value is an error.
* A not-null property that isn't posted on a new object stays unloaded, without an error. A posted null for a `string` property is stored as `string.Empty`.
* `ModelState.IsValid` and the result of `TryUpdateModelAsync` are `false` after any of these errors, while `IsValid` on the object can still be `true` (the bad value was never stored). Check both.

```csharp
// Wrong: saves the object without the rejected value and hides the error from the user
await TryUpdateModelAsync(order);
if (order.IsValid)
    order = await order.SaveAsync();

// Right
if (await TryUpdateModelAsync(order) && order.IsValid)
    order = await order.SaveAsync();
else
    return View(order);
```

## Limiting what is bound

```csharp
// Only bind CustomerName and LineItems (an included child list or child object is bound as a whole)
await TryUpdateModelAsync(order, "", o => o.CustomerName, o => o.LineItems);
```

```csharp
[HttpPost]
public async Task<IActionResult> Create([Bind("CustomerName,LineItems")] OrderEdit order)
```

```csharp
public partial class OrderEdit : BusinessBase<OrderEdit>
{
    public static readonly PropertyInfo<decimal> CreditLimitProperty = RegisterProperty<decimal>(nameof(CreditLimit));
    [BindNever]   // never bound from a post, even if the field is present
    public decimal CreditLimit
    {
        get => GetProperty(CreditLimitProperty);
        set => SetProperty(CreditLimitProperty, value);
    }
}
```

`[Bind]` on a child's class applies to that child's properties.

## Limits

* New list items and child objects are created with the property's or list's declared type. Polymorphic children bind correctly only when they already exist (the `TryUpdateModelAsync` approach).
* Posting a list never removes items.
* Lists whose `AllowNew` is `false` ignore posted items beyond their existing ones.
* Read-only child objects aren't bound.
* A request that isn't a form post binds to a new object with no values set.
* ASP.NET Core MVC and Razor Pages don't support trimming, so the binder isn't trim-annotated.

## Changes from CSLA 10

| CSLA 10 | CSLA 11 |
|---|---|
| Bound only the root's properties (plus the items of a root list) | Binds child objects and child lists at any depth |
| `TryUpdateModelAsync(model)` bound into a separate new object; your object didn't get the values | Binds into the object you pass |
| Ignored `[BindNever]`, `[Bind]` and include lists | Honors them |
| Didn't wait for async rules | Waits for async rules in the whole graph |
| Set unposted child properties to `null` | Leaves them alone |
| List item count = posted fields / property count (wrong with child properties) | Uses the indexes in the field names |
| Non-form request threw | Binds to a new object |
| Also set `private`/`protected`/`init`/get-only and registered-only properties (with `LoadProperty`), including a posted hidden `Id` | Binds only properties with a public setter; take keys from the route |
| A value the setter rejected (including a denied write) was stored with `LoadProperty` and could be saved | Not stored; ModelState error added |
| An unconvertible value threw and failed the request | ModelState error (`ModelBinderPropertyValueNotAccepted`) |
| All fields parsed with the current culture | `__Invariant` fields parsed with the invariant culture |

## Related

* `AspNetCoreConfiguration.md` - ASP.NET Core setup
* `EditableRoot.md`, `EditableChild.md`, `EditableChildList.md` - the stereotypes being bound
* `UpgradingToCsla11.md` - all CSLA 10 to 11 changes
