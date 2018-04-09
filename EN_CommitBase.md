# Basic Save Operation
There is no change tracking in Mego, which means that all new additions, updates, and deletions require the developer's discretion. Mego will actually submit each data operation to the database and execute it.
## Adding Data
```c#
using (var db = new OrderManageEntities())
{
    db.Products.Add(new Product()
    {
        Id = 1,
        Name = "New Product",
        Code = "P1"
    });
    db.Executor.Execute();
}
```
## Update Data
```c#
using (var db = new OrderManageEntities())
{
    var data = new Product()
    {
        Id = 1,
        Name = "New Product",
        Code = "P1"
    };
    db.Products.Update(data);
    db.Executor.Execute();
}
```
## Delete Data
```c#
using (var db = new OrderManageEntities())
{
    db.Products.Remove(new Product()
    {
        Id = 1
    });
    db.Executor.Execute();
}
```
## Multiple Submissions At Once
In the following example, when performing the final operation, Mego automatically merges the additions, updates, and modifications into one command submission.
```c#
using (var db = new OrderManageEntities())
{
    var item = db.Products.First();
    db.Products.Add(new Product()
    {
        Id = 1,
        Name = "New Product",
        Code = "P1"
    });

    item.Name += "A";
    db.Products.Update(item);

    db.Products.Remove(new Product() { Id = 12 });
    db.Executor.Execute();
}
```

[\[Document Index\]](EN_Index)