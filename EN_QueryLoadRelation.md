# Loading Relational Data
Mego allows you to use the navigation properties in the model to load related data objects. Currently only mandatory loading of data objects is supported. The relationship data can only be loaded if the relationship is correctly configured. For related content, refer to the [Relational Configuration] (EN_CreateModelAdvanced.md) document.
## Loading Object Properties
You can use the `Include` method to specify the relevant data to include in the query results. In the following two examples, the orders returned in the results will contain the corresponding customer's data populated into the Customer property.
```c#
using (var db = new OrderManageEntiti())
{
    var data = db.Orders.Include(a => a.Customer).ToArray();
}
```
```c#
using (var db = new OrderManageEntiti())
{
    var data = db.Orders.Include(“Customer”).ToArray();
}
```
## Loading Collection Properties
This example will load all the details related to the order and the order.
```c#
using (var db = new OrderManageEntiti())
{
    var data = db.Orders.Include(a => a.Details).ToArray();
}
```
## Loading Data and Filtering
Filtering the loaded collection data, this example loads the details of all orders with orders that have a price greater than 100.
```c#
using (var db = new OrderManageEntiti())
{
    var data = db.Orders.Include(a => a.Details.Where(a => a.Price > 100).ToArray();
}
```
## Multilevel Loading and Filtering
```c#
using (var db = new OrderManageEntities())
{
    var query = db.Orders.Include(
        a => a.Details
            .Include(b => b.Product)
        ).ToArray();
}
```
## Loading Relational Data and Paging
```c#
using (var db = new OrderManageEntities())
{
    var query = db.Orders.Include(
        a => a.Details
            .Include(b => b.Product)
        ).Skip(5).Take(5).ToArray();
}
```
## Loading Relational Data and Aggregation
When we load the relevant data, we also want to aggregate aggregate operations.
```c#
using (var db = new OrderManageEntities())
{
    var query = from a in db.Orders.Include(a => a.Details)
                select new
                {
                    Order = a,
                    MaxId = a.Details.Max(m => m.Id)
                };
    var data = query.ToArray();
}
```

[\[Document Index\]](EN_Index)