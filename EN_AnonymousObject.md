# Anonymous Object Manipulation
Since ordinary CLR types can be mapped to data tables, anonymous types are also possible. Mego provides APIs for manipulating data tables for anonymous types to facilitate temporary additions, deletions, and modifications. We need to create an anonymous type in the operation so that we can tell Mego what column you need to operate on. Due to the limitations of the framework, you must include an attribute named Id as the primary key of the operation in the type, and you need to explicitly declare the name of the data table that you are manipulating. For example, in the following code examples, after the data set object is created, all the data operations supported in the framework can be performed like a normal data set.

## Anonymous Object Query
```c#
using (var db = new OrderManageEntities())
{
    var item = new { Id = 0, Name = "", Code = "" };
    var ds = db.Set(item, "Customers");
    var data = (from a in ds
                where a.Id > 20 && a.Id < 30
                select a).ToArray();
}
```
## Adding Data Using Anonymous Objects
```c#
using (var db = new OrderManageEntities())
{
    var data = new
    {
        Id = 10000,
        Name = "Customer 100",
        Code = "C100",
        Address1 = "A",
        Address2 = "B",
        Zip = "Z"
    };
    db.Set(data, "Customers").Add(data);
    db.Executor.Execute();
}
```
## Update Data Using Anonymous Object
```c#
using (var db = new OrderManageEntities())
{
    var newitem = new { Id = 10, Name = "Customer 100" };
    db.Set(newitem, "Customers").Update(newitem);
    db.Executor.Execute();
}
```
## Delete data Using Anonymous Object
```c#
using (var db = new OrderManageEntities())
{
    db.Set(new { Id = 0 }, "OrderDetails").Remove(new { Id = 10 });
    db.Executor.Execute();
}
```
Supplement: The above example uses the database table name directly for the sake of clarity. If the declared data table name is replaced with a temporary table, this allows the anonymous object to directly manipulate the temporary table.

[\[Document Index\]](EN_Index)