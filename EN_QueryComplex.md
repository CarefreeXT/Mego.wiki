# Complex Query
Mego also supports some more advanced LLINQ query writing. This article only lists some of them.
## Group Summary Query
```c#
using (var db = neOrderManageEntities())
{
    var query = from a in db.Products
                group a by a.Category into g
                select new
                {
                    g.Key,
                    Count = g.Count(),
                    Max = g.Max(a => a.Id)
                };
    var data = query.ToArray();
}
```
## Group Query and Paging
```c#
using (var db = new OrderManageEntities())
{
    var query = (from a in db.Products
                 group a by a.Category into g
                 select new
                 {
                     g.Key,
                     List = g
                 })
                 .Skip(2).Take(2);
    var data = query.ToArray();
}
```
## Group Query and Summary
```c#
using (var db = new OrderManageEntities())
{
    var query = from a in db.Orders
                join b in db.OrderDetails on a.Id equals b.OrderId into g
                select new
                {
                    Order = a,
                    MaxId = g.Max(m => m.Id)
                };
    var data = query.ToArray();
}
```
## Join Group Query and Paging
```c#
using (var db = new OrderManageEntities())
{
    var query = (from a in db.Orders
                 join b in db.OrderDetails on a.Id equals b.OrderId into g
                 select new
                 {
                     Order = a,
                     List = g
                 })
                 .Skip(5).Take(5);
    var data = query.ToArray();
}
```

[\[Document Index\]](EN_Index)