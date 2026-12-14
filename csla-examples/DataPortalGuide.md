# In-Depth Guide to the CSLA .NET Data Portal

The CSLA .NET Data Portal is a powerful and foundational component that abstracts all data access into a consistent and configurable pattern. It enables the creation of a robust business layer that is independent of its physical deployment architecture. This guide provides an in-depth look at the concepts, components, and operations that make up the data portal.

**Related documents:**
- `SolutionArchitecture.md` - Comprehensive guide to solution structure and the three-tier architecture
- `Data-Access.md` - Concrete DAL implementation examples using ADO.NET and Entity Framework Core
- `Glossary.md` - Quick reference for data portal operations and attributes
- `DataPortalOperation*.md` - Detailed examples for each data portal operation (Create, Fetch, Insert, Update, Delete, Execute)
- `DataPortalChannels.md` - In-depth guide to data portal channels and implementing custom transport protocols

## 1. What is the Data Portal?

At its core, the data portal is a software abstraction layer that provides a standard, centralized mechanism for all business object persistence operations: creating, retrieving, updating, and deleting (CRUD). It acts as a gateway between your business objects and your data access logic.

The primary benefits of using the data portal are:

*   **Architectural Abstraction:** It decouples your business and UI logic from the physical deployment model. You can switch between a simple 2-tier (client-to-database) architecture and a multi-tier (client-to-application-server-to-database) architecture by changing configuration settings, with no changes to your business logic code.
*   **Centralized Security:** It provides a single point of entry to the application server, allowing for centralized and consistent application of authentication and authorization rules for all data access.
*   **Consistent Persistence:** It establishes a uniform pattern for how all business objects are persisted, making the codebase easier to understand and maintain.
*   **Location Transparency:** Business objects are "mobile" and can move from a client to a server and back. The data portal handles this communication, making the physical location of the data access code transparent to the UI and business logic.

A simplified view of the data portal as a single entry point:

```mermaid
graph LR
    A[Client UI] --> B[Data Portal]
    B --> C[Data Access Layer / Database]
```

## 2. Key Components of the Data Portal

The data portal is not a single class, but a system of cooperating components that work together on both the client and the server.

### Client-Side Data Portal

This is the component your application code interacts with directly. It is exposed via the `IDataPortal<T>` interface, which you inject into your UI or factory classes.

Its primary responsibilities are:

*   Reading configuration settings to determine if the data access logic should be executed locally or on a remote server.
*   Loading the appropriate "client-side proxy" to handle the configured network transport protocol (e.g., HTTP).
*   Serializing the business object and other message data (like the user's identity) to be sent to the server.
*   Receiving the result from the server and deserializing it back into a business object.

Example of injecting and using the client-side data portal:

```csharp
public class CustomerViewModel
{
    private readonly IDataPortal<CustomerEdit> _customerPortal;

    public CustomerViewModel(IDataPortal<CustomerEdit> customerPortal)
    {
        _customerPortal = customerPortal;
    }

    public async Task FetchCustomer(int id)
    {
        var customer = await _customerPortal.FetchAsync(id);
        // ... use the customer object
    }
}
```

### Data Portal Proxies and Channels

A "data portal channel" is the combination of a client-side proxy and a server-side host that enables communication over a specific network protocol. CSLA abstracts the underlying transport mechanism, allowing you to choose the best fit for your application.

*   **`HttpProxy` (Default):** The built-in channel that communicates over standard HTTP/S. It is simple, firewall-friendly, and the most common choice.
*   **Custom Channels:** You can create your own channels to support other protocols like gRPC, RabbitMQ, or any other transport you need. This is an advanced extensibility point.

The client-side data portal selects the configured proxy, which then handles the details of communicating with its corresponding host on the server.

**For detailed information on channels, including architecture, built-in channels (HTTP, gRPC, RabbitMQ), and implementing custom channels, see [DataPortalChannels.md](DataPortalChannels.md).**

### Server-Side Host

The server-side host is the public endpoint on your application server that listens for incoming requests from a client-side proxy. For the default HTTP channel, the host is typically an ASP.NET Core MVC controller.

Example `DataPortalController` in an ASP.NET Core project:

```csharp
[Route("api/[controller]")]
[ApiController]
public class DataPortalController : Csla.Server.Hosts.HttpPortalController
{
    // The base controller handles POST requests and routes them
    // to the server-side data portal.
    public DataPortalController(ApplicationContext applicationContext)
        : base(applicationContext) { }
}
```

This controller acts as the public-facing gateway to the server-side data portal logic.

### Server-Side Data Portal

This component runs on the application server (or locally if so configured) and orchestrates the actual data access operation.

Its responsibilities include:

*   Receiving the request from the client.
*   Setting the server thread's context, including the user's identity (`ClaimsPrincipal`) and culture.
*   Wrapping the data access operation in a transaction if requested.
*   Routing the call to the appropriate method on either the business object itself or a dedicated "object factory."

The server-side data portal can manage transactions declaratively using the `[Transactional]` attribute on your data access methods:

```csharp
[Update]
[Transactional(TransactionalTypes.TransactionScope)]
private void Update([Inject] IMyDataAccess dal)
{
    // This code will run within a TransactionScope
    // to ensure atomicity.
    dal.UpdateData(this.FieldManager.GetChildren());
}
```

The transactional routing looks like this:

```mermaid
graph TD
    A[Data Portal Call] --> B[Server-Side Portal]
    B --> C{Has Transactional attribute?}
    C -->|Yes| D[Wrap in TransactionScope]
    D --> E[Invoke Data Access Method]
    C -->|No| E
```

Values that the attribute doesn't specify (isolation level, timeout, async flow option) come from `CslaOptions.DataOptions` (`DefaultTransactionIsolationLevel`, `DefaultTransactionTimeoutInSeconds`, `DefaultTransactionAsyncFlowOption`). The default async flow option is `TransactionScopeAsyncFlowOption.Suppress`, so for an `async` data portal method that awaits inside the transaction, specify `TransactionScopeAsyncFlowOption.Enabled` on the attribute or set it as the default:

```csharp
[Update]
[Transactional(TransactionalTypes.TransactionScope, TransactionIsolationLevel.ReadCommitted, TransactionScopeAsyncFlowOption.Enabled)]
private async Task Update([Inject] IMyDataAccess dal)
{
    await dal.UpdateDataAsync(/* ... */);
}
```

To enable async flow for every transactional method at once, set the default in configuration:

```csharp
services.AddCsla(o =>
    o.DataOptions.DefaultTransactionAsyncFlowOption = TransactionScopeAsyncFlowOption.Enabled);
```

With `Suppress`, the ambient transaction doesn't flow across `await`, so data access after an `await` may not be in the transaction and disposing the scope on another thread throws. To avoid escalating to a distributed (DTC) transaction, share one scoped, open connection for the whole data portal operation. See `TransactionsAsync.md` for details and guidance on converting synchronous data access to async.

> **CSLA 11:** `TransactionalAttribute` no longer copies the `DataOptions` defaults when it is constructed. Unspecified values are resolved when the transaction is created, so configuration changes are always honored. `TimeoutInSeconds` is now `int?` and `AsyncFlowOption` is now `TransactionScopeAsyncFlowOption?`; both are `null` when the attribute doesn't set them. The `DataOptions` defaults are per `CslaOptions` instance instead of static. The server-side data portal creates the `TransactionScope` through an `ITransactionScopeFactory` service (default `DefaultTransactionScopeFactory`), which you can replace with `AddServerSideDataPortal(cfg => cfg.RegisterTransactionScopeFactory<MyFactory>())` to adjust the transaction per operation. See `v11/TransactionScopeFactory.md`.

## 3. Data Portal Operations

The data portal standardizes on a set of five operations. You implement methods in your business object (or an object factory) decorated with attributes corresponding to these operations.

| Operation | Attribute | Purpose |
| :-------- | :-------- | :------ |
| **Create** | `[Create]` | Creates a new business object instance and initializes it with default values, which may come from the database. |
| **Fetch** | `[Fetch]` | Retrieves data for an existing business object from the database and loads it into the object. |
| **Update** | `[Insert]`, `[Update]`, `[DeleteSelf]` | Persists changes to an editable object. The data portal automatically calls the correct method based on the object's state (`IsNew`, `IsDirty`, `IsDeleted`). |
| **Delete** | `[Delete]` | Immediately deletes a business object's data from the database based on criteria. |
| **Execute** | `[Execute]` | Runs a command or process on the server. Used for operations that don't fit the standard CRUD model. |

> **CSLA 11:** The data portal only invokes methods that have an operation attribute. Older versions also found methods by name (`DataPortal_Fetch`, `Child_Update`, and so on) when no attribute was present, controlled by `DataPortalOptions.UseLegacyOperationMethods`. In CSLA 11 that fallback and the option are removed, so a legacy-named method without an attribute is never called (analyzer CSLA0014 is now a warning and its code fix adds the attribute). The CSLA source generators are bundled in the `Csla` package: declare classes that have operation methods `partial` (analyzer CSLA0024) and the generator emits code that calls them directly instead of through reflection; non-partial classes still work through reflection. You can also add `[DataPortalExtensions]` to a class to generate strongly typed `IDataPortal<T>` / `IChildDataPortal<T>` extension methods for its operations. See `v11/UpgradingToCsla11.md`, `v11/DataPortalOperationDispatch.md`, and `v11/DataPortalExtensions.md`.

### Example: The Fetch Operation

1.  **Client Code:** The client calls `FetchAsync`, passing criteria to identify the object.
    ```csharp
    var customer = await _customerPortal.FetchAsync(customerId);
    ```
2.  **Server-Side Implementation:** The data portal invokes the method marked with `[Fetch]` in your business class.
    ```csharp
    public partial class CustomerEdit : BusinessBase<CustomerEdit>
    {
        // ... properties

        [Fetch]
        private void Fetch(int id, [Inject] ICustomerDal dal)
        {
            var data = dal.Fetch(id);
            using (BypassPropertyChecks)
            {
                // Load object properties from data
                this.Name = data.Name;
            }
        }
    }
    ```

## 4. The Object Factory Model

By default, the data portal calls methods directly on the business object (e.g., `[Fetch]` in `CustomerEdit`). As an alternative, you can tell the data portal to use a separate "factory" object to contain the data access logic.

There are four basic locations where you can implement data access code, summarized in the table below.

| Data portal invokes | Data access location | Pros | Cons |
| :-- | :-- | :-- | :-- |
| Business object methods | **Recommended technique**; In separate Data Access layer, typically loaded using a layer of indirection; Known as *Encapsulated Invocation* | Business object encapsulation is preserved, and provides clean separation between Business layer and Data Access layer | Requires careful design of Data Access layer interface to avoid coupling between business and Data Access layers |
| Business object methods | Directly in business object methods; Known as *Encapsulated Implementation* | Simplest model, and business object encapsulation is preserved | Lacks separation between Business layer and Data Access layer |
| Factory object methods | Directly in factory object methods; Known as *Factory Implementation* | Provides clean separation between Business layer and Data Access layer | Breaks business object encapsulation |
| Factory object methods | In separate Data Access layer, typically loaded using a layer of indirection; Known as *Factory Invocation* | Most complex model, breaks business object encapsulation, and involves an extra layer of indirection that is typically not needed |

This is done by decorating the business class with the `[ObjectFactory]` attribute:

```csharp
[ObjectFactory(typeof(CustomerFactory))]
public class CustomerEdit : BusinessBase<CustomerEdit>
{
    // ... properties ... NO data access methods here
}
```

You then create a factory class that contains the data access methods:

```csharp
public class CustomerFactory(ApplicationContext applicationContext, ICustomerDal dal)
    : ObjectFactory(applicationContext)
{
    // The factory is created through DI, so services can be constructor-injected.
    // CSLA 10.2+ also supports [Inject] parameters on factory methods.
    public CustomerEdit Fetch(int id)
    {
        var customer = (CustomerEdit)ApplicationContext.CreateInstanceDI(typeof(CustomerEdit));
        var data = dal.Fetch(id);
        using (BypassPropertyChecks(customer))
        {
            customer.Name = data.Name;
        }
        MarkOld(customer);
        return customer;
    }
}
```

**Pros of the Factory Model:**

*   Achieves a very strong separation of concerns between business logic (in the business object) and data access logic (in the factory).

**Cons of the Factory Model:**

*   The factory needs to manipulate the internal state of the business object, which can feel like it breaks encapsulation (`BypassPropertyChecks`, `MarkOld`).
*   It introduces another class to maintain for each business object.

See `ObjectFactory.md` for complete details on the factory model.

The **recommended approach** for most scenarios is the default "encapsulated invocation" model, where the data portal calls methods on the business object itself. This preserves encapsulation while still allowing for clean separation by having the business object method immediately delegate the call to a separate Data Access Layer (DAL) component, which is injected into the method.

## 5. Differentiating Root and Child Data Portal Operations

The data portal operations discussed so far (`[Create]`, `[Fetch]`, `[Update]`, etc.) are considered **root operations**. They are initiated by a consumer outside the business object graph, such as the UI layer, and they operate on a root business object (e.g., `EditableRoot`, `ReadOnlyList`).

However, once a root operation is executing on the logical server, the parent business object often needs to perform persistence operations on its child objects. These nested operations are handled by the **child data portal**.

The child data portal is invoked from within the data access methods of the *parent* object. It uses a different set of attributes to identify the methods on the child object that should be called.

### Child Operation Attributes

Here are the attributes for child data portal operations:

| Child Operation | Attribute | Purpose |
| :-------------- | :-------- | :------ |
| **Create Child** | `[CreateChild]` | Creates a new child object instance, typically called when the parent is being created. |
| **Fetch Child** | `[FetchChild]` | Retrieves data for a child object, typically called from the parent's `[Fetch]` method. |
| **Update Child** | `[InsertChild]`, `[UpdateChild]`, `[DeleteSelfChild]` | Persists changes to a child object. This is called from the parent's `[Update]` method. The data portal automatically calls the correct method on the child based on its state. |

> **CSLA 11:** Child operations also require the attribute; a `Child_Fetch` or `Child_Update` method without `[FetchChild]`/`[UpdateChild]` is never called. `BusinessBase`, `BusinessListBase`, and `BusinessBindingListBase` have a `protected virtual Child_Create()` marked `[CreateChild]`, which runs when you create a child with no criteria and the class has no better matching `[CreateChild]` method (the `BusinessBase` version checks business rules). For list classes, the data portal calls `Child_UpdateAsync` (marked `[UpdateChild]`); the synchronous `Child_Update()` helper has no attribute and is only for calling from your own `[Update]`/`[Insert]`/`[DeleteSelf]` methods.

### Typical Workflow: Root Operation Triggering Child Operations

Consider fetching a root `Order` object that contains a child collection of `LineItem` objects.

1.  **Client Invocation (Root):** The UI calls the root data portal to fetch the `Order`.
    ```csharp
    // In the UI or ViewModel
    var order = await dataPortal.FetchAsync<Order>(orderId);
    ```
2.  **Parent's Data Access (Root):** The data portal executes the `[Fetch]` method on the `Order` object. Inside this method, the parent fetches its own data and then uses the child data portal to fetch its children.
    ```csharp
    // Inside the Order class
    [Fetch]
    private void Fetch(int orderId, [Inject] IOrderDal dal, [Inject] IChildDataPortal<LineItems> childPortal)
    {
        // 1. Fetch parent's own data
        var orderData = dal.GetOrder(orderId);
        this.OrderDate = orderData.OrderDate;
        // ... load other parent properties

        // 2. Use the child data portal to fetch the child collection
        this.LineItems = childPortal.FetchChild(orderId);
    }
    ```
3.  **Child's Data Access (Child):** The `childPortal.FetchChild()` call executes the method marked with `[FetchChild]` on the `LineItems` child object.
    ```csharp
    // Inside the LineItems class (the child collection)
    [FetchChild]
    private void FetchChild(int orderId, [Inject] ILineItemDal dal, [Inject] IChildDataPortal<LineItem> itemPortal)
    {
        // Fetch the collection of line item data for the given orderId
        var itemsData = dal.GetLineItemsForOrder(orderId);
        foreach (var itemData in itemsData)
        {
            // Create and add child items to this collection
            var newItem = itemPortal.FetchChild(itemData);
            this.Add(newItem);
        }
    }
    ```

This clear distinction between root and child operations ensures that child objects cannot be directly accessed from the client, enforcing the parent-child relationship and the integrity of the object graph.

### Exception: Server-Side Root Operations

It is important to note that code executing on the logical server *can* still invoke the **root data portal**. This is a common and powerful pattern, often used within a command object to orchestrate operations on multiple, independent root objects within a single server-side transaction.

For example, a command object's `[Execute]` method might call `dataPortal.FetchAsync<Customer>(...)` and `dataPortal.FetchAsync<Product>(...)` to work with two different root objects before performing some combined action.

