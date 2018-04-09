# Quick Overview
`Mego` is a lightweight, extensible, and cross-platform data access technology.

**Mego** is an Object Relational Mapper (O/RM) that enables .NET developers to use .NET objects to process databases. It eliminates the need for most of the data access code that developers often need to write. **Mego** supports multiple database engines. See database providers for details.

If you want to learn by writing code, we will recommend one of our getting started guides to get you started using **Mego**.

## Get **Mego**
**Mego** itself supports multiple databases and does not publish specific database versions. Here are two ways to get it from [Nuget] (https://www.nuget.org/packages/Caredev.Mego/). In Visual Studio, use the package manager console:
```
Install-Package Caredev.Mego
```
Or for the NET Core developers can use the dotnet command to install:
```
dotnet add package Caredev.Mego
```
## Model
When using Mego, use the model to perform data access. The model consists of entity classes and derived contexts that represent the session with the database. All operations for querying and saving data are done by the context. See [Create model] (EN_CreateModelBase.md) for more information.```
```c#
    public class OrderManageEntities : DbContext
    {
        public OrderManageEntities()
            : base("OrderConn")
        { }
        
        public DbSet<Customer> Customers { get; set; }
    }

    public class Customer
    {
        public int Id { get; set; }
        
        public string Name { get; set; }
    }
```
## Query
Use Language-Integrated Query (LINQ) to retrieve an instance of a data object from a database. See [Query Data] (EN_QueryBase.md) for more information.
```c#
using (var db = new OrderManageEntities())
{
    var query = from a in db.Customers
               where a.Id > 3
               orderby a.Name
               select a;
    var list = query.ToList();
}
```
## Save Data
Use CLR objects to create, delete, and modify data in the database. See [Save Data] (EN_CommitBase.md) for more information.
```c#
 using (var db = newOrderManageEntities())
 {
     var item = new Customer() { Id = 1, Name = "Customer" };
     db.Customers.Add(item);
     db.Executor.Execute();
 }
```

[\[Document Index\]](EN_Index)