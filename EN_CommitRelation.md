# Save Relational Data
Since there is no change tracking of the object, the operation of the relationship needs to be explicitly specified by the developer, and Mego will affect the corresponding relationship property after successful execution.
## Add Relationship
In the following example, if successful, the Customer property of source becomes the target object.
```c#
using (var db = CreateContext())
{
    var source = new Order() { Id = 1 };
    var target = new Customer { Id = 2 };
    db.Orders.AddRelation(source, s => s.Customer, target);
    db.Executor.Execute();
}
```
## Change Relationship
There is no concept of changing the relationship in Mego. All changes to the relationship can be seen as new relationships.
```c#
using (var db = CreateContext())
{
    var source = new Order() { Id = 1 };
    var target = new Customer { Id = 2 };
    db.Orders.AddRelation(source, s => s.Customer, target);
    db.Executor.Execute();
}
```
## Delete Relationship
In the following example, the source's Customer property will be empty if executed successfully.
```c#
 using (var db = CreateContext())
 {
    var source = new Order() { Id = 1 };
    var target = new Customer { Id = 2 };
    db.Orders.RemoveRelation(source, s => s.Customer, target);
    db.Executor.Execute();
 }
```

[\[Document Index\]](EN_Index)