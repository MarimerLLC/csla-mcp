# Editable Child List Stereotype

The Editable Child List stereotype represents a collection of editable child objects that is itself a child of a parent object. Both the list and its items are managed through the parent's lifecycle.

**Key Characteristics**:

* The list itself is a child object (contained within a parent)
* Contains editable child objects
* Derives from `BusinessListBase<T, C>` where T is the list type, C is the contained child type
* Uses child data portal operations (`[CreateChild]`, `[FetchChild]`)
* List and its items are saved through parent's save operation
* Cannot exist independently - always part of a parent
* Enforces `AllowNew` and `AllowRemove` (CSLA 11): adding or removing items when the matching property is `false` throws `NotSupportedException`
* Declared `partial` so the CSLA 11 source generator can call its operation methods directly (analyzer `CSLA0024`)
* No `[CslaImplementProperties]` on the list class: a list has no properties to generate, and CSLA 11 reports it as warning `CSLA0030`. A list takes only `partial` (and `[DataPortalExtensions]` if you use the generated data portal methods); keep `[CslaImplementProperties]` on the item classes

**Important**: The list is created and fetched by the parent, and saved when the parent saves (via `FieldManager.UpdateChildrenAsync()`).

**Common use cases**: Order contains list of order items, Customer contains list of addresses, Invoice contains list of line items.

## Implementation Example

This example demonstrates a child list of order items contained within an order.

```csharp
using System;
using System.Threading.Tasks;
using Csla;

namespace MyApp.Business
{
    public partial class OrderItemList : BusinessListBase<OrderItemList, OrderItemEdit>
    {
        [CreateChild]
        private void CreateChild()
        {
            // Initialize empty list
        }

        [FetchChild]
        private async Task FetchChild(int orderId, [Inject] IOrderItemDal dal, [Inject] IChildDataPortal<OrderItemEdit> itemPortal)
        {
            // Get ALL items for this order in ONE database call
            var items = await dal.GetAllForOrderAsync(orderId);
            
            // Load items into list
            using (LoadListMode)
            {
                foreach (var itemData in items)
                {
                    // Pass data to child - avoids N+1 query problem
                    var item = await itemPortal.FetchChildAsync(itemData);
                    Add(item);
                }
            }
        }
    }
}
```

## Parent Containing Child List

Here's how a parent object manages a child list:

```csharp
[CslaImplementProperties]
public partial class OrderEdit : BusinessBase<OrderEdit>
{
    public partial int Id { get; private set; }
    public partial DateTime OrderDate { get; set; }
    
    // Child list property
    public partial OrderItemList Items { get; private set; }

    [Create]
    private async Task Create([Inject] IChildDataPortal<OrderItemList> itemsPortal)
    {
        LoadProperty(OrderDateProperty, DateTime.Today);
        
        // Create empty child list
        var items = await itemsPortal.CreateChildAsync();
        LoadProperty(ItemsProperty, items);
        
        await BusinessRules.CheckRulesAsync();
    }

    [Fetch]
    private async Task Fetch(int id, [Inject] IOrderDal dal, [Inject] IChildDataPortal<OrderItemList> itemsPortal)
    {
        var data = await dal.GetAsync(id);
        LoadProperty(IdProperty, data.Id);
        LoadProperty(OrderDateProperty, data.OrderDate);
        
        // Fetch child list (which will fetch all children)
        var items = await itemsPortal.FetchChildAsync(data.Id);
        LoadProperty(ItemsProperty, items);
        
        await BusinessRules.CheckRulesAsync();
    }

    [Insert]
    private async Task Insert([Inject] IOrderDal dal)
    {
        var result = await dal.InsertAsync(new OrderData { OrderDate = OrderDate });
        LoadProperty(IdProperty, result.Id);
        
        // This will cascade to child list and all its children
        await FieldManager.UpdateChildrenAsync();
    }

    [Update]
    private async Task Update([Inject] IOrderDal dal)
    {
        await dal.UpdateAsync(new OrderData { Id = Id, OrderDate = OrderDate });
        
        // This will cascade to child list and all its children
        await FieldManager.UpdateChildrenAsync();
    }
}
```

**Always load the child list in every parent `[Create]` and `[Fetch]`** (and `[CreateChild]`/`[FetchChild]` when the parent is itself a child). In a nullable-enabled project, `public partial OrderItemList Items { get; private set; }` is generated as a not-null property with no default value:

* the parent's getter returns `OrderItemList` without `!`, so UI code can use `order.Items.Add(...)` safely;
* if an operation leaves it null, the data portal throws `InvalidOperationException` naming `Items` at the end of that operation (wrapped in `DataPortalException` for `IDataPortal<T>` callers), and analyzer CSLA0033 warns at build time;
* `LoadProperty(ItemsProperty, null)` throws `ArgumentNullException`.

For a new parent, create an empty list with the injected `IChildDataPortal<OrderItemList>`, as in `Create` above; don't leave it null "until the first item is added". Declare the property `OrderItemList?` only if the list is truly optional or lazy loaded.

The list itself has no managed properties, so the not-null check doesn't apply to its items: each item is checked by the child data portal when it is created, fetched or saved.

## Child List vs Root List

### Editable Child List (BusinessListBase as child)

* The list itself is a child of a parent object
* Contains **editable child objects**
* Uses `[CreateChild]` and `[FetchChild]` operations
* Fetched by parent using `IChildDataPortal<ListType>`
* Saved through parent's `FieldManager.UpdateChildrenAsync()`
* Use when the collection belongs to a parent entity

```csharp
// Parent creates/fetches the child list
var items = await itemsPortal.CreateChildAsync();
LoadProperty(ItemsProperty, items);

// Parent saves - which saves the list and all its children
await order.SaveAsync();
```

### Editable Root List (BusinessListBase as root)

* The list itself is a root object
* Contains **editable child objects**
* Uses `[Create]`, `[Fetch]`, and `[Update]` operations
* Fetched using `IDataPortal<ListType>`
* Saved directly via list's `Save()` method
* Use when the collection is a top-level entity

See `EditableRootList.md` for root list examples.

## Performance: Avoiding N+1 Queries

**Critical**: The child list's `FetchChild` should get ALL child data in ONE database query, then pass individual rows to each child item's `FetchChild`.

```csharp
[FetchChild]
private async Task FetchChild(int orderId, [Inject] IOrderItemDal dal, [Inject] IChildDataPortal<OrderItemEdit> itemPortal)
{
    // ONE database call to get all items
    var items = await dal.GetAllForOrderAsync(orderId);
    
    using (LoadListMode)
    {
        foreach (var itemData in items)
        {
            // No database call - just loads from data
            var item = await itemPortal.FetchChildAsync(itemData);
            Add(item);
        }
    }
}
```

Each child item receives its data directly:

```csharp
// In OrderItemEdit class
[FetchChild]
private async Task FetchChild(OrderItemData data)
{
    // No database call - just load from data parameter
    LoadProperty(IdProperty, data.Id);
    LoadProperty(ProductNameProperty, data.ProductName);
    LoadProperty(QuantityProperty, data.Quantity);
    LoadProperty(PriceProperty, data.Price);
    
    await BusinessRules.CheckRulesAsync();
}
```

**Performance Note**: This pattern is essential. Having each child make its own database call would result in N+1 queries.

## Using the Child List

### Adding Items (in UI or business logic)

```csharp
// Get the parent order
var order = await orderPortal.FetchAsync(orderId);

// Create new child item
var newItem = await itemPortal.CreateChildAsync();
newItem.ProductName = "Widget";
newItem.Quantity = 5;

// Add to parent's child list
order.Items.Add(newItem);

// Save parent (which saves the list and all its children)
order = await order.SaveAsync();
```

### Editing Items

```csharp
var order = await orderPortal.FetchAsync(orderId);

// Edit an item
var item = order.Items[0];
item.Quantity = 10;

// Save parent (which updates the modified child)
order = await order.SaveAsync();
```

### Deleting Items

```csharp
var order = await orderPortal.FetchAsync(orderId);

// Remove from list (marks child for deletion)
order.Items.RemoveAt(0);

// Save parent (which deletes the removed child)
order = await order.SaveAsync();
```

## Key Points

### Child List Lifecycle

1. **Create**: Parent creates empty child list via `IChildDataPortal<ListType>.CreateChildAsync()` (required when the list property is not-null)
2. **Fetch**: Parent fetches populated child list via `IChildDataPortal<ListType>.FetchChildAsync(criteria)`
3. **Save**: Parent calls `FieldManager.UpdateChildrenAsync()` which cascades to list and all items

### No Direct Persistence

* Child lists never have `[Insert]`, `[Update]`, or `[Delete]` operations
* The list's children are saved through their own `[InsertChild]`, `[UpdateChild]`, `[DeleteSelfChild]` operations
* All persistence happens through parent's save operation

### Data Portal Operations

Child lists only use:

* `[CreateChild]` - Initialize new empty list
* `[FetchChild]` - Load list with children from database

You don't write an `[UpdateChild]` method for the list. `BusinessListBase` has a `Child_UpdateAsync` method marked `[UpdateChild]` that saves the deleted and changed children. If you need custom logic, override `Child_UpdateAsync`. In CSLA 11 the data portal no longer finds methods by name, so if you override the synchronous `Child_Update(params object[])` helper instead, you must add `[UpdateChild]` to the override or it is never called. Likewise, an empty `[CreateChild]` method is optional: `BusinessListBase` has a default `Child_Create()` marked `[CreateChild]`.

### Business Rules

Child lists can have authorization rules but typically don't have validation rules. Validation usually happens on the child items themselves.

### Managing Child Items

Use standard list operations to manage items:

* `Add(item)` - Add new child item
* `RemoveAt(index)` - Mark child for deletion
* `Clear()` - Mark all children for deletion
* `list[index]` - Access child for editing

All changes are tracked and persisted when the parent saves.

### AllowNew and AllowRemove

In CSLA 11, `BusinessListBase` enforces `AllowNew` and `AllowRemove`. Both default to `true`.

* When `AllowNew` is `false`, `AddNew`, `AddNewAsync`, `Add`, `AddRange` and `Insert` throw `NotSupportedException`.
* When `AllowRemove` is `false`, `Remove`, `RemoveAt`, `Clear` and `RemoveItemAsync` throw `NotSupportedException`.
* Replacing an item through the indexer is still allowed, and n-level undo, deserialization and graph merging are not affected.

The setters are `protected`, and `LoadListMode` does not bypass the check, so set them to `false` only AFTER the items are loaded:

```csharp
[FetchChild]
private async Task FetchChild(int orderId, [Inject] IOrderItemDal dal, [Inject] IChildDataPortal<OrderItemEdit> itemPortal)
{
    var items = await dal.GetAllForOrderAsync(orderId);

    using (LoadListMode)
    {
        foreach (var itemData in items)
            Add(await itemPortal.FetchChildAsync(itemData));
    }

    // This order's items can be edited, but not added or removed
    AllowNew = false;
    AllowRemove = false;
}
```

Setting `AllowNew = false` before the loop would make `Add` throw. The values are serialized with the list, so they are kept when the data portal returns the parent to the client.
