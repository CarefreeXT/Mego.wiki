# Basic Query
Mego uses language-integrated queries (LINQ) to query data from a database. LINQ allows you to write strongly typed queries based on derived contexts and entity classes using C# (or other .NET languages). The representation of the LINQ query is passed to the database provider and translated into a database-specific query language (eg SQL of a relational database).
>The models for the document code examples are based on [models used for test cases] (https://github.com/CarefreeXT/Mego/tree/master/test/Caredev.Mego.Tests/Models).
## Load All Data
```c#
using (var db = new OrderManageEntitie())
{
    var list = db.Products.ToList();
}
```
## Loading Single Data
More commonly used methods support `First()`, `Single()`, and `ElementAt()`.
```c#
using (var db = new OrderManageEntit())
{
    var data = db.Products.FirstOrDefault();
}
```
```c#
using (var db = new OrderManageEntit())
{
    var data = db.Products.ElementAt(4);
}
```
## Summary Query
```c#
using (var db = new OrderManageEntit())
{
    var data = db.Products.Count();
}
```
## Query Filter
```c#
using (var db = new OrderManageEnti())
{
    var data = db.Products.Where(a => a.Name.Contains("P")).ToArray();
}
```
## Query Projection
```c#
using (var db = new OrderManageEntiti())
{
    var query = from a in db.Products
                select new
                {
                    a.Id,
                    a.Name
                };
    var data = query.ToList();
}
```
## Query Pagination
```c#
using (var db = new OrderManageEntities())
{
    var data = db.Products.Take(10).Skip(20);
}
```
## Inner Join Query
```c#
using (var db = new OrderManageEntities())
{
    var query = from a in db.Products
                join b in db.Customers on a.Id equals b.Id
                select new { a, b };
    var data = query.ToList();
}
```
## Left Join Query
```c#
using (var db = new OrderManageEntities())
{
    var query = from a in db.Products
                join b in db.Customers on a.Id equals b.Id into g
                from b in g.DefaultIfEmpty()
                select new { a, b };
    var data = query.ToList();
}
```
## Multiple Query Connections
```c#
using (var db = new OrderManageEntities())
{
    var query = (from a in db.Customers
                 select new
                 {
                     a.Id,
                     a.Code,
                     a.Name
                 })
                .Concat
                (from b in db.Products
                 select new
                 {
                     b.Id,
                     b.Code,
                     b.Name
                 });
    var data = query.ToArray();
}
```

[\[Document Index\]](EN_Index)