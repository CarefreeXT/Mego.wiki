# Native SQL Operations
We believe that a framework cannot solve all problems. In the development process, there are still situations in which you need to directly manipulate SQL statements. Therefore, Mego provides some APIs to facilitate the handling of such situations.
## Value Query
```c#
using (var db = new OrderManageEntities())
{
    var sql = @"SELECT MAX(Id) FROM dbo.Products";
    var value = db.Database.SqlQuery<int>(sql).Single();
}
```
## Data Query
You can use a SQL statement to return the result of a query to an object of the specified type.
```c#
using (var db = new OrderManageEntities())
{
    var sql = @"SELECT Id ,Code ,Name ,Category ,IsValid FROM dbo.Products";
    var data = db.Database.SqlQuery<Product>(sql);
}
```
## Execute the stored procedure
You can execute a stored procedure with parameters. Parameters We use parameters that start with 0 to match specific API XML documents and return execution results to objects of the specified type.
```c#
using (var db = new OrderManageEntities())
{
    var data = db.Database.SqlQuery<Product>("EXEC GetProductById @p0;", 12);
}
```
## Execute SQL Commands
```c#
using (var db = new OrderManageEntities())
{
    var data = db.Database.ExecuteSqlCommand("EXEC Task @p0;", 12);
}
```

[\[Document Index\]](EN_Index)