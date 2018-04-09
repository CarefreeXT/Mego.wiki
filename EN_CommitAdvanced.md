# Complex Save Operation
The Mego framework also provides a more powerful data commit API to simplify development while also guaranteeing performance.
## Specify Property To Add Data
A data object is specified in this column, and only three columns of data are inserted. The last two properties are inserted as expressions.
```c#
using (var db = new OrderManageEntities())
{
    db.Customers.Add(a => new Customer()
    {
        Id = a.Id,
        Name = a.Name + "a",
        Address1 = a.Address1 + a.Address2
    }, new Customer()
    {
        Id = 10000,
        Name = "sdfdsf",
        Address1 = "a",
        Address2 = "b"
    });
    db.Executor.Execute();
}
```
## Specifying Property For Change Data
This example specifies to update the Name and Address1 properties of a data object, and the value of Address1 is calculated.
```c#
using (var db = new OrderManageEntities())
{
    var data = db.Customers.First();
    data.Address1 = "aaaa";
    data.Address2 = "bbbb";
    db.Customers.Update(a => new Customer()
    {
        Name = a.Name,
        Address1 = a.Address2 + "-" + a.Address1
    }, data);
    db.Executor.Execute();
}
```
## Condition To Delete Data
This example specifies to delete all Warehouses that satisfy Number equal to 1.
```c#
using (var db = new OrderManageEntities())
{
    var operate = db.Warehouses.Remove(a => a.Number == 1);
    db.Executor.Execute(operate);
}
```
## Jointly Add Data
In this example, the result will be queried from the corresponding data table of Product and inserted into the data table corresponding to Customer.
```c#
using (var db = new OrderManageEntities())
{
    var operate = db.Customers.Add(from a in db.Products
                                   where a.Id > 5
                                   select new Customer()
                                   {
                                       Id = a.Id + 10000,
                                       Name = a.Name,
                                       Code = a.Name,
                                       Address1 = a.Code
                                   });
    db.Executor.Execute(operate);
}
```
## Jointly Updating Data
In this example, the same data as the primary key is looked up from Customer and Product and the specified field is updated.
```c#
using (var db = new OrderManageEntities())
{
    var operate = db.Customers.Update(from b in db.Customers
                                      join a in db.Products on b.Id equals a.Id
                                      where a.Id > 100
                                      select new Customer()
                                      {
                                          Name = a.Name,
                                          Code = a.Name,
                                          Address1 = a.Code,
                                      });
    db.Executor.Execute(operate);
}
```
## Jointly Delete Data
```c#
using (var db = new OrderManageEntities())
{
    var operate = db.Warehouses.Remove(from a in db.Warehouses
                                       from b in db.Customers
                                       where a.Id == b.Id && a.Number > 100
                                       select a);
    db.Executor.Execute(operate);
}
```

[\[Document Index\]](EN_Index)