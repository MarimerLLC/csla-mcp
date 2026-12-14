# Windows Forms Configuration (Modern)

CSLA supports Windows Forms applications using modern development practices, including dependency injection (DI). This guide focuses on configuring a Windows Forms application for greenfield development, which may differ from legacy approaches.

## Overview

Modern Windows Forms applications can leverage the same DI and configuration concepts as ASP.NET Core and other modern platforms. This simplifies the setup and promotes a consistent architecture across your ecosystem.

**Key characteristics:**

- All code executes on the client
- The local data portal is used by default
- Configuration is done in `Program.cs` using a host builder
- Services, forms, and pages are registered for DI

## Greenfield Configuration

For new Windows Forms applications, it is recommended to use a host builder to configure your application services, including CSLA.

### Application Startup

Configure CSLA and other services in `Program.cs`:

```csharp
using Csla.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using System;
using System.Windows.Forms;

namespace WinFormsExample
{
  static class Program
  {
    [STAThread]
    static void Main()
    {
      Application.SetHighDpiMode(HighDpiMode.SystemAware);
      Application.EnableVisualStyles();
      Application.SetCompatibleTextRenderingDefault(false);

      var host = new HostBuilder()
        .ConfigureServices((hostContext, services) =>
        {
          services.AddTransient<MainForm>();
          services.AddTransient<Pages.HomePage>();
          services.AddTransient<Pages.PersonEditPage>();
          services.AddTransient<Pages.PersonListPage>();

          services.AddTransient<DataAccess.IPersonDal, DataAccess.PersonDal>();
          services.AddCsla(o => o.AddWindowsForms());
        })
        .Build();

      host.UseCsla();

      Application.Run(host.Services.GetService<MainForm>());
    }
  }
}
```

## Brownfield Configuration

For existing Windows Forms applications where dependency injection is not used, CSLA can be configured by exposing a `Csla.ApplicationContext` instance as an app-wide static property. This approach uses the service locator pattern, where the application's code can use the static `ApplicationContext` property to access the underlying DI container and create CSLA services.

### Application Startup

Configure CSLA in `Program.cs` and expose a static `ApplicationContext` property:

```csharp
using System;
using System.Windows.Forms;
using Csla;
using Csla.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace BrownfieldWinForms
{
  static class Program
  {
    [STAThread]
    static void Main()
    {
      Application.EnableVisualStyles();
      Application.SetCompatibleTextRenderingDefault(false);
      
      var services = new ServiceCollection();
      services.AddCsla(o => o.AddWindowsForms());
      var provider = services.BuildServiceProvider();
      ApplicationContext = provider.GetService<ApplicationContext>();

      Application.Run(new MainForm());
    }

    public static ApplicationContext ApplicationContext { get; private set; }
  }
}
```

Your code can then access any CSLA service via this static property. For example, you can get a data portal instance like this:

```csharp
var portal = Program.ApplicationContext.GetRequiredService<IDataPortal<MyBusinessClass>>();
```

## Key Configuration Points

### AddWindowsForms()

The `AddWindowsForms()` extension method configures CSLA for Windows Forms hosting:

```csharp
builder.Services.AddCsla(options => options.AddWindowsForms());
```

This registers services required for a Windows Forms application to work correctly, such as binding list converters.

### UseCsla()

The `UseCsla()` method on the host applies the CSLA configuration:

```csharp
host.UseCsla();
```

This should be called after the host is built.

## Using CSLA in a Form

### Form with Dependency Injection

Inject the data portal and other services into your forms and user controls:

```csharp
using BusinessLayer;
using Csla;
using Csla.Windows;
using Microsoft.Extensions.DependencyInjection;
using System;
using System.Windows.Forms;

namespace WinFormsExample.Pages
{
  public partial class PersonEditPage : UserControl
  {
    private IDataPortal<PersonEdit> _portal;
    private PersonEdit _person;

    public PersonEditPage(IDataPortal<PersonEdit> portal)
    {
      _portal = portal;
      InitializeComponent();
    }

    public async void LoadData(int id)
    {
      if (id == -1)
        _person = await _portal.CreateAsync();
      else
        _person = await _portal.FetchAsync(id);
      personEditBindingSource.DataSource = _person;
    }

    private async void saveButton_Click(object sender, EventArgs e)
    {
      personEditBindingSource.EndEdit();
      _person = await _person.SaveAsync();
      // TODO: navigate back to list page
    }
  }
}
```

### Form without Dependency Injection

In an application that doesn't use DI, you can get a data portal instance from the static `ApplicationContext` property:

```csharp
using BusinessLayer;
using Csla;
using System;
using System.Windows.Forms;

namespace BrownfieldWinForms.Pages
{
  public partial class PersonEditPage : UserControl
  {
    private IDataPortal<PersonEdit> _portal;
    private PersonEdit _person;

    public PersonEditPage()
    {
      _portal = Program.ApplicationContext.GetRequiredService<IDataPortal<PersonEdit>>();
      InitializeComponent();
    }

    public async void LoadData(int id)
    {
      if (id == -1)
        _person = await _portal.CreateAsync();
      else
        _person = await _portal.FetchAsync(id);
      personEditBindingSource.DataSource = _person;
    }

    private async void saveButton_Click(object sender, EventArgs e)
    {
      personEditBindingSource.EndEdit();
      _person = await _person.SaveAsync();
      // TODO: navigate back to list page
    }
  }
}
```

`SaveAsync()` on the business object throws when the save fails (`DataPortalException`) or the object isn't savable, so wrap it in `try`/`catch` and check `IsSavable` first.

> **CSLA 11:** Windows Forms has no CSLA view model type of its own, but you can use the common `Csla.Mvvm.ViewModel<T>` (in the `Csla` package) directly. Pass an `ApplicationContext` to its constructor (`ManageObjectLifetime` is `false` by default). Its `RefreshAsync`/`SaveAsync` don't throw; they set `Exception` and `ViewModelErrorText` and raise `Error`. `Model` is replaced by the saved object, so rebind after saving:
>
> ```csharp
> using Csla;
> using Csla.Mvvm;
>
> public partial class PersonEditPage : UserControl
> {
>   private readonly IDataPortal<PersonEdit> _portal;
>   private readonly ViewModel<PersonEdit> _vm;
>
>   // Csla.ApplicationContext, not System.Windows.Forms.ApplicationContext (CS0104)
>   public PersonEditPage(IDataPortal<PersonEdit> portal, Csla.ApplicationContext applicationContext)
>   {
>     _portal = portal;
>     _vm = new ViewModel<PersonEdit>(applicationContext);
>     InitializeComponent();
>   }
>
>   public async void LoadData(int id)
>   {
>     await _vm.RefreshAsync(async () =>
>       id == -1 ? await _portal.CreateAsync() : await _portal.FetchAsync(id));
>     personEditBindingSource.DataSource = _vm.Model;
>   }
>
>   private async void saveButton_Click(object sender, EventArgs e)
>   {
>     personEditBindingSource.EndEdit();
>     await _vm.SaveAsync();
>     if (_vm.Exception is null && string.IsNullOrEmpty(_vm.ViewModelErrorText))
>       personEditBindingSource.DataSource = _vm.Model;
>     else
>       MessageBox.Show(_vm.ViewModelErrorText);
>   }
> }
> ```
>
> Bind buttons to `CanSave`, `CanCancel` and the other status properties; the view model implements `INotifyPropertyChanged`. To get the `ApplicationContext` some other way, derive from `ViewModel<T>`, use the protected parameterless constructor and override `ResolveApplicationContext()`. See `v11/ViewModels.md`.

## Data Binding

Windows Forms data binding is a powerful feature that works well with CSLA business objects. The `BindingSource` component is key to this integration.

-   Set the `BindingSource`'s `DataSource` property to your CSLA business object.
-   Set the `DataSourceUpdateMode` property to `OnPropertyChanged` to ensure the UI and object are synchronized.
-   Bind UI controls to the `BindingSource`.

CSLA business objects implement `INotifyPropertyChanged`, so any changes made in the UI will be immediately reflected in the object, and any changes made in the object (e.g., by business rules) will be reflected in the UI.

## Authorization: ReadWriteAuthorization

`Csla.Windows.ReadWriteAuthorization` is an extender component that applies the business object's property authorization rules (`ReadProperty`, `WriteProperty`) to data-bound controls. Use it instead of setting `Enabled`/`ReadOnly` by hand.

1. Add a `ReadWriteAuthorization` component to the form or user control (Toolbox, or in code as below).
2. Set its `ApplyAuthorization` extender property to `true` on each bound control (Properties window: "ApplyAuthorization on readWriteAuthorization1").
3. Call `ResetControlAuthorization()` **every time** the bound object or the user changes: after setting `DataSource`, after a save (the saved object is a new instance), and after login/logout. It doesn't run on its own.

```csharp
using Csla;
using Csla.Windows;
using System;
using System.Windows.Forms;

public partial class PersonEditPage : UserControl
{
    private readonly IDataPortal<PersonEdit> _portal;
    private PersonEdit _person;

    public PersonEditPage(IDataPortal<PersonEdit> portal)
    {
        _portal = portal;
        InitializeComponent();
        // Designer-generated code does the equivalent of:
        //   readWriteAuthorization1 = new ReadWriteAuthorization(components);
        //   readWriteAuthorization1.SetApplyAuthorization(nameTextBox, true);
        //   readWriteAuthorization1.SetApplyAuthorization(salaryTextBox, true);
    }

    // async void: catch here, or the exception reaches Application.ThreadException
    public async void LoadData(int id)
    {
        try
        {
            _person = await _portal.FetchAsync(id);
            personEditBindingSource.DataSource = _person;
            readWriteAuthorization1.ResetControlAuthorization();
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message);
        }
    }

    private async void saveButton_Click(object sender, EventArgs e)
    {
        personEditBindingSource.EndEdit();
        try
        {
            _person = await _person.SaveAsync();
            personEditBindingSource.DataSource = _person;
            readWriteAuthorization1.ResetControlAuthorization();
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message);
        }
    }
}
```

What it does to each control with `ApplyAuthorization = true`:

| Rule result | Effect |
| --- | --- |
| Read denied | `Enabled = false` and the bound property of the control shows an empty value (`null`, or the default for a value type) |
| Write denied, control has a `ReadOnly` property (`TextBox`) | `ReadOnly = true` |
| Write denied, no `ReadOnly` property | `Enabled = false` |
| `Label` | Write rules are ignored; read rules apply |

**Requirements and mistakes:**

- The control's `DataBindings` must use a `BindingSource` whose `Current` is the business object. A control bound directly to the object (`textBox.DataBindings.Add("Text", person, "Name")`) is skipped.
- The binding's data member must be the property name, because it is passed to `IAuthorizeReadWrite.CanReadProperty(string)`/`CanWriteProperty(string)`.
- `ReadWriteAuthorization` handles **property** rules only. For Save use `IsSavable`, which checks `CreateObject` for a new object, `EditObject` for an existing one and `DeleteObject` for a deleted one. For other per-type rules (Delete, New buttons), use `BusinessRules.HasPermission`:

```csharp
// Save: IsSavable picks CreateObject/EditObject/DeleteObject from the object's state
// (an EditObject check alone is wrong for a new object). Refresh it when the object changes.
saveButton.Enabled = _person.IsSavable;

// applicationContext: inject Csla.ApplicationContext (not System.Windows.Forms.ApplicationContext)
deleteButton.Enabled = Csla.Rules.BusinessRules.HasPermission(
    applicationContext, Csla.Rules.AuthorizationActions.DeleteObject, typeof(PersonEdit));
newButton.Enabled = Csla.Rules.BusinessRules.HasPermission(
    applicationContext, Csla.Rules.AuthorizationActions.CreateObject, typeof(PersonEdit));
```

In CSLA 11 you can bind these buttons to `Csla.Mvvm.ViewModel<T>` instead (`CanSave`, `CanDelete`, `CanEditObject`, `CanDeleteObject`). For method rules, use `CanExecuteMethod`. See `UiAuthorization.md`.

## Multi-Tier Configuration

If your Windows Forms application calls a separate data portal server, you need to configure a client-side data portal proxy.

```csharp
builder.Services.AddCsla(options => options
  .AddWindowsForms()
  .DataPortal(dp => dp
    .AddClientSideDataPortal(client => client
      .UseHttpProxy(proxy => proxy
        .DataPortalUrl = "https://appserver.example.com/api/DataPortal"))));
```

## Best Practices

1.  **Use dependency injection** - Always inject `IDataPortal<T>` rather than using static methods.
2.  **Use a host builder** - Configure your application using the `IHostBuilder` for a modern, DI-first approach.
3.  **Use the `BindingSource` component** - This is the best way to manage data binding between your UI controls and CSLA business objects.
4.  **Use async methods** - Prefer `FetchAsync`, `SaveAsync`, etc. for a responsive user interface.
5.  **Handle validation** - Check `IsSavable` before calling `SaveAsync()`. In CSLA 11, `IsSavable` can be `false` while an async per-type authorization rule is running (the object is busy); `await obj.WaitForIdle()` first if your rules are async.
6.  **Register DAL services** - Use dependency injection for data access layer components if using the local data portal.
7.  **Use `ReadWriteAuthorization`** - Let it apply property authorization to bound controls, and call `ResetControlAuthorization()` after every rebind or user change.

