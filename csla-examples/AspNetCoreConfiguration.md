# ASP.NET Core MVC and Razor Pages Configuration

CSLA supports ASP.NET Core MVC and Razor Pages applications with straightforward configuration. Both frameworks share nearly identical CSLA setup, making them easy to configure for server-side web applications.

## Overview

ASP.NET Core MVC and Razor Pages are server-side rendering frameworks that run entirely on the server. Unlike Blazor, there is no client/server boundary for the data portal, which simplifies configuration significantly.

**Key characteristics:**

- All code executes on the server
- No data portal proxy configuration needed (unless using a separate app server)
- Standard ASP.NET Core authentication and authorization
- Simple dependency injection setup

## Basic Configuration

### Razor Pages Application

Configure CSLA in `Program.cs` for a Razor Pages application:

```csharp
using Csla.Configuration;
using Csla.Web.Mvc;

var builder = WebApplication.CreateBuilder(args);

// Add Razor Pages with CSLA model binder
builder.Services.AddRazorPages().AddMvcOptions(options =>
{
    options.ModelBinderProviders.Insert(0, new CslaModelBinderProvider());
});

// Required for CSLA ASP.NET Core integration
builder.Services.AddHttpContextAccessor();

// Add CSLA services
builder.Services.AddCsla(o => o
    .AddAspNetCore());

// Register your data access layer
builder.Services.AddTransient(typeof(DataAccess.IPersonDal), typeof(DataAccess.PersonDal));

var app = builder.Build();

// Configure the HTTP request pipeline
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();

app.UseRouting();

app.UseAuthorization();

app.MapRazorPages();

app.Run();
```

### MVC Application

Configure CSLA in `Program.cs` (or `Startup.cs`) for an MVC application:

```csharp
using Csla.Configuration;
using Csla.Web.Mvc;

var builder = WebApplication.CreateBuilder(args);

// Add MVC with CSLA model binder
builder.Services.AddControllersWithViews(options =>
{
    options.ModelBinderProviders.Insert(0, new CslaModelBinderProvider());
});

// Required for CSLA ASP.NET Core integration
builder.Services.AddHttpContextAccessor();

// Add CSLA services
builder.Services.AddCsla(o => o
    .AddAspNetCore());

// Register your data access layer
builder.Services.AddTransient(typeof(DataAccess.IPersonDal), typeof(DataAccess.PersonDal));

var app = builder.Build();

// Configure the HTTP request pipeline
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();

app.UseRouting();

app.UseAuthorization();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.Run();
```

### Legacy Startup.cs Configuration

For applications using the legacy `Startup.cs` pattern:

```csharp
public class Startup
{
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }

    public IConfiguration Configuration { get; }

    public void ConfigureServices(IServiceCollection services)
    {
        services.AddAuthorization();
        services.AddHttpContextAccessor();

        // For MVC:
        services.AddControllersWithViews(options =>
            options.ModelBinderProviders.Insert(0, new CslaModelBinderProvider()));
        
        // Or for Razor Pages:
        // services.AddRazorPages().AddMvcOptions(options =>
        //     options.ModelBinderProviders.Insert(0, new CslaModelBinderProvider()));

        services.AddCsla(o => o.AddAspNetCore());
        
        // Register DAL services
        services.AddTransient(typeof(DataAccess.IPersonDal), typeof(DataAccess.PersonDal));
    }

    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }
        else
        {
            app.UseExceptionHandler("/Home/Error");
        }
        
        app.UseStaticFiles();
        app.UseRouting();
        app.UseAuthorization();

        app.UseEndpoints(endpoints =>
        {
            endpoints.MapControllerRoute(
                name: "default",
                pattern: "{controller=Home}/{action=Index}/{id?}");
        });

        app.UseCsla();
    }
}
```

## Key Configuration Points

### AddAspNetCore()

The `AddAspNetCore()` extension method configures CSLA for ASP.NET Core hosting:

```csharp
builder.Services.AddCsla(o => o
    .AddAspNetCore());
```

This registers:

- `ApplicationContextManagerHttpContext` as the context manager
- HTTP context accessor integration
- MVC model binder support

### CslaModelBinderProvider

The CSLA model binder enables proper binding of CSLA business objects in controller actions and page handlers:

```csharp
options.ModelBinderProviders.Insert(0, new CslaModelBinderProvider());
```

This model binder:

- Properly handles CSLA object state during model binding
- Supports validation integration with ASP.NET Core model state
- Works with both MVC controllers and Razor Page handlers

`AddAspNetCore()` already inserts `CslaModelBinderProvider` at position 0 (through `AddMvcCore`), so the explicit `Insert` above is optional.

> **CSLA 11:** `CslaModelBinder` binds the whole editable object graph: root properties, editable child objects and editable child lists at any depth (`Address.Street`, `Children[0].GrandChildren[1].Name`), using the field names the tag helpers generate in `for` loops. `TryUpdateModelAsync(model)` binds **into the object you pass** (only posted values are set; other properties and children are untouched). The binder honors `[BindNever]`, `[Bind]` and the `TryUpdateModelAsync` include list, waits for async rules in the graph, no longer sets unposted child properties to `null`, and binds a non-form request to a new object instead of throwing. An action parameter is bound to a **new** graph (`IsNew == true`, saves as an insert), so for edits fetch the object and bind into it:
>
> ```csharp
> [HttpPost]
> public async Task<IActionResult> Edit(int id)
> {
>     var person = await _personPortal.FetchAsync(id);
>     if (await TryUpdateModelAsync(person) && person.IsSavable)
>     {
>         person = await person.SaveAsync();
>         return RedirectToAction("Index");
>     }
>     return View(person);
> }
> ```
>
> Posting a list never removes items (remove them in the controller), lists with `AllowNew == false` ignore posted items past their existing ones, and new children are created with the declared type (polymorphic children bind only when they already exist). See `v11/AspNetCoreModelBinding.md`.
>
> **CSLA 11:** The binder binds only properties with a **public setter**, so a key such as `Id { get; private set; }` posted in a hidden field is not bound: take the key from the route and fetch the object as above (or, in a `Csla.Web.Mvc.Controller`, call `LoadProperty(person, PersonEdit.IdProperty, id)`). A value the setter rejects (write authorization denied, setter exception, unconvertible value, posted null for a not-null non-`string` property) is not stored and adds a ModelState error, so check `ModelState.IsValid` (or the `TryUpdateModelAsync` result) as well as the object's state before saving. The Razor Pages `PageModel<T>` reports broken rules under `Item.<Property>`. See `v11/AspNetCoreModelBinding.md`.

### HttpContextAccessor

CSLA requires access to the HTTP context for proper context management:

```csharp
builder.Services.AddHttpContextAccessor();
```

> **Note:** The `AddAspNetCore()` method automatically registers the HTTP context accessor, but explicitly adding it ensures clarity and prevents issues if the order of registration changes.

## Using CSLA in Razor Pages

### Page Model with Dependency Injection

Inject the data portal into your page models:

```csharp
using BusinessLibrary;
using Csla;
using Microsoft.AspNetCore.Mvc.RazorPages;

namespace MyApp.Pages
{
    public class ListPeopleModel : PageModel
    {
        private readonly IDataPortal<PersonList> _portal;

        public ListPeopleModel(IDataPortal<PersonList> portal)
        {
            _portal = portal;
        }

        public PersonList PersonList { get; set; }

        public async Task OnGet()
        {
            PersonList = await _portal.FetchAsync();
        }
    }
}
```

### View Imports

Add CSLA tag helpers in `_ViewImports.cshtml`:

```cshtml
@using MyApp
@namespace MyApp.Pages
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper *, Csla.AspNetCore
```

## Using CSLA in MVC Controllers

### Controller with Dependency Injection

Inject the data portal into your controllers:

```csharp
using BusinessLibrary;
using Csla;
using Microsoft.AspNetCore.Mvc;

namespace MyApp.Controllers
{
    public class PersonController : Controller
    {
        private readonly IDataPortal<PersonEdit> _personPortal;
        private readonly IDataPortal<PersonList> _listPortal;

        public PersonController(
            IDataPortal<PersonEdit> personPortal,
            IDataPortal<PersonList> listPortal)
        {
            _personPortal = personPortal;
            _listPortal = listPortal;
        }

        public async Task<IActionResult> Index()
        {
            var list = await _listPortal.FetchAsync();
            return View(list);
        }

        public async Task<IActionResult> Edit(int id)
        {
            var person = await _personPortal.FetchAsync(id);
            return View(person);
        }

        [HttpPost]
        public async Task<IActionResult> Edit(PersonEdit person)
        {
            if (person.IsSavable)
            {
                person = await person.SaveAsync();
                return RedirectToAction("Index");
            }
            return View(person);
        }
    }
}
```

## Authentication Configuration

### Cookie Authentication

Add standard ASP.NET Core authentication:

```csharp
using Microsoft.AspNetCore.Authentication.Cookies;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie();

builder.Services.AddRazorPages();
builder.Services.AddHttpContextAccessor();
builder.Services.AddCsla(o => o.AddAspNetCore());

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

app.MapRazorPages();

app.Run();
```

CSLA automatically uses the authenticated user from the HTTP context for authorization rules.

## Using Authorization Rules in Pages and Views

Show, hide and protect UI from the business object's authorization rules; don't repeat role checks in views or controllers. See `UiAuthorization.md` for the underlying APIs.

### Razor Pages: PageModel&lt;T&gt;

Derive from `Csla.AspNetCore.RazorPages.PageModel<T>` (its `Item` property holds the business object):

| Member | Rule checked |
| --- | --- |
| `CanCreateItem()`, `CanGetItem()`, `CanEditItem()`, `CanDeleteItem()` | Per-type `CreateObject`, `GetObject`, `EditObject`, `DeleteObject` for `T` |
| `GetPropertyInfo("Name")` | Returns `Csla.AspNetCore.PropertyInfo` for `Item`: `CanRead`, `CanWrite`, `ErrorText`, `WarningText`, `InformationText`, `IsBusy` |

```csharp
using Csla;
using Microsoft.AspNetCore.Mvc;

public class EditPersonModel(ApplicationContext applicationContext, IDataPortal<PersonEdit> portal)
    : Csla.AspNetCore.RazorPages.PageModel<PersonEdit>(applicationContext)
{
    public async Task<IActionResult> OnGetAsync(int id)
    {
        // Forbid() needs a configured authentication scheme (see Cookie Authentication);
        // without one it throws InvalidOperationException. Use StatusCode(403) in that case.
        if (!CanGetItem())
            return Forbid();
        Item = await portal.FetchAsync(id);
        return Page();
    }
}
```

```cshtml
@page "{id:int}"
@model EditPersonModel
@{
    var salary = Model.GetPropertyInfo(nameof(PersonEdit.Salary));
}
@if (salary.CanRead)
{
    <label asp-for="Item.Salary"></label>
    if (salary.CanWrite)
    {
        <input asp-for="Item.Salary" />
    }
    else
    {
        <span>@Model.Item!.Salary.ToString("C")</span>
    }
    <span class="text-danger">@salary.ErrorText</span>
}
@if (Model.CanEditItem())
{
    <button type="submit">Save</button>
}
```

- Call `GetPropertyInfo` **after** `Item` is set. Results are cached by property name for the page instance and keep the `Item` they were created with.
- A property the user can't write is rendered as text, not as an input, so it isn't posted and keeps its fetched value when you bind into a fetched object.
- `Can*Item()` uses the synchronous `BusinessRules.HasPermission`. With an async per-type rule it throws (`ArgumentOutOfRangeException` in CSLA 10 and earlier, `InvalidOperationException` while the rule runs in CSLA 11). Keep those rules synchronous or call `BusinessRules.HasPermissionAsync` yourself.

### MVC Views: Html.HasPermission

`Csla.Web.Mvc.HtmlExtensions` (in `Csla.AspNetCore`) adds `Html.HasPermission` overloads that return `granted` or `denied` markup:

| Overload | Checks |
| --- | --- |
| `HasPermission(action, typeof(T), granted, denied)` | Per-type rule (`CreateObject`, `GetObject`, `EditObject`, `DeleteObject`) |
| `HasPermission(action, typeof(T), Func<IHtmlHelper, HtmlString> grantedAction)` | Per-type rule; renders nothing when denied |
| `HasPermission(action, target, member, granted, denied)` | `ReadProperty`, `WriteProperty` or `ExecuteMethod` on `target` (any `IAuthorizeReadWrite`) for `member` (an `IPropertyInfo` or `Csla.MethodInfo`) |
| `HasPermission(action, target, member, grantedAction, deniedAction)` | Same, with `Func<IHtmlHelper, HtmlString>` for both results |

`granted`/`denied` can be `string` or `HtmlString`; strings are emitted **without HTML encoding**.

```cshtml
@using Csla.Rules
@using Csla.Web.Mvc
@model PersonEdit

@* per type: static markup only *@
@Html.HasPermission(AuthorizationActions.DeleteObject, typeof(PersonEdit),
    "<button type=\"submit\" formaction=\"/Person/Delete\">Delete</button>", "")

@* per property: use the object directly so values are HTML-encoded *@
@if (Model.CanReadProperty(PersonEdit.SalaryProperty))
{
    if (Model.CanWriteProperty(PersonEdit.SalaryProperty))
    {
        <input asp-for="Salary" />
    }
    else
    {
        <span>@Model.Salary.ToString("C")</span>
    }
}
```

- **Never** pass user data (names, descriptions) in a `string` `granted`/`denied` argument; it isn't encoded (XSS). Use `@if` with `CanReadProperty`/`CanWriteProperty` for anything that renders values.
- The per-type overloads use the synchronous `BusinessRules.HasPermission` (see the Razor Pages note on async rules).

### MVC Controllers and Razor Pages: Policy with CslaPermissionRequirement

Protect an action or page with a per-type rule through ASP.NET Core authorization. CSLA doesn't register `CslaPermissionHandler` for MVC, so register it and a policy:

```csharp
using Csla.Rules;
using Csla.Web.Mvc;
using Microsoft.AspNetCore.Authorization;

builder.Services.AddScoped<IAuthorizationHandler, CslaPermissionHandler>();
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("EditPerson", policy => policy.AddRequirements(
        new CslaPermissionRequirement(AuthorizationActions.EditObject, typeof(PersonEdit))));
});
```

```csharp
[Authorize(Policy = "EditPerson")]
public async Task<IActionResult> Edit(int id) { /* ... */ }
```

- `CslaPermissionHandler` fails unauthenticated users, then evaluates the rule with `BusinessRules.HasPermissionAsync`, so async per-type rules work.
- Blazor has its own `Csla.Blazor.CslaPermissionRequirement` and `[HasPermission]` attribute (see `BlazorDataBinding.md`). If a file imports both `Csla.Blazor` and `Csla.Web.Mvc`, qualify the type name (CS0104).
- The `Csla.Web.Mvc.HasPermissionAttribute` action filter exists only for ASP.NET MVC 5 on .NET Framework; in ASP.NET Core use the policy above.

## Multi-Tier Configuration

### Using a Separate Data Portal Server

If your web application calls a separate data portal server:

```csharp
builder.Services.AddCsla(o => o
    .AddAspNetCore()
    .DataPortal(dp => dp
        .AddClientSideDataPortal(client => client
            .UseHttpProxy(proxy => proxy
                .DataPortalUrl = "https://appserver.example.com/api/DataPortal"))));
```

### Hosting a Data Portal Endpoint

To expose a data portal endpoint from your web application:

```csharp
// Add controllers for the data portal
builder.Services.AddControllers();

builder.Services.AddCsla(o => o
    .AddAspNetCore()
    .DataPortal(dp => dp
        .AddServerSideDataPortal()));

// ...

app.MapControllers();
```

Create a data portal controller:

```csharp
using Csla;
using Microsoft.AspNetCore.Mvc;

[Route("api/[controller]")]
[ApiController]
public class DataPortalController : Csla.Server.Hosts.HttpPortalController
{
    public DataPortalController(ApplicationContext applicationContext)
        : base(applicationContext)
    {
    }
}
```

## Comparison: Razor Pages vs MVC

| Feature | Razor Pages | MVC |
| --------- | ------------- | ----- |
| CSLA Configuration | Identical | Identical |
| Service Registration | `AddRazorPages()` | `AddControllersWithViews()` |
| Routing | Page-based (`@page`) | Controller-based |
| Data Portal Injection | PageModel constructor | Controller constructor |
| Model Binder | Same `CslaModelBinderProvider` | Same `CslaModelBinderProvider` |

Both frameworks use the same CSLA configuration. The only differences are in how ASP.NET Core routes requests.

## Best Practices

1. **Use dependency injection** - Always inject `IDataPortal<T>` rather than using static methods
2. **Register the model binder** - The CSLA model binder is essential for proper object binding
3. **Add HttpContextAccessor** - Required for CSLA's context management
4. **Use async methods** - Prefer `FetchAsync`, `SaveAsync`, etc. for better scalability
5. **Handle validation** - Check `IsSavable` before calling `SaveAsync()`. In CSLA 11, if the `CreateObject`/`EditObject`/`DeleteObject` authorization rule is async, the first read of `IsSavable` returns `false` and marks the object busy until the rule completes; call `await obj.WaitForIdle()` and then read `IsSavable` again
6. **Register DAL services** - Use dependency injection for data access layer components
7. **Read authorization from the business layer** - Use `PageModel<T>.Can*Item()`/`GetPropertyInfo`, `Html.HasPermission`, `CanReadProperty`/`CanWriteProperty` and `CslaPermissionRequirement` policies instead of role checks in views

## Troubleshooting

### Business Object State Not Preserved

If business object state is lost during post-back:

- Verify `CslaModelBinderProvider` is registered
- Ensure it's inserted at position 0 in the provider list

### Context Not Available

If you get errors about missing context:

- Verify `AddHttpContextAccessor()` is called
- Ensure `AddAspNetCore()` is called in CSLA configuration

### Data Portal Not Working

If data portal calls fail:

- For local data portal: Verify DAL services are registered
- For remote data portal: Check the data portal URL and network connectivity
- Ensure business object assemblies are referenced correctly

## Notes

- ASP.NET Core MVC and Razor Pages are much simpler to configure than Blazor because all code runs on the server
- No client/server state synchronization is needed
- Authentication automatically flows through HTTP context
- The same CSLA configuration works for both MVC and Razor Pages
