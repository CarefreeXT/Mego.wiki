# Transactions
Transactions allow atomic processing of multiple database operations. If the transaction was committed, all operations have been successfully applied to the database. If the transaction is rolled back, no action is applied to the database.
## Default Behavior
By default, if the database provider supports transactions, a single commit operation will be applied to the transaction. If any of the changes fail, the transaction is rolled back and no changes are applied to the database. This means that the commit operation can guarantee complete success, or keep the database unchanged if an error occurs.

For most applications, this default behavior is sufficient. If your application requires it, you should only manually control the transaction.

Since Mego supports data DDL operations, implicit transaction commits exist in some databases. Therefore, it is necessary to strictly prevent situations in which commit operations and DDL operations are performed at the same time.
## Local Business
Mego supports local transactions by default, but users can use the API to customize their own transaction processing, mainly in the following two points.
1. `Database.BeginTransaction()`: An easier way for the user to initiate and complete transactions on his own DbContext - allows multiple operations to be combined in the same transaction, so all commits or all can be rolled back to One.
2. `Database.UseTransaction()`: This allows DbContext to use transactions that are started outside the framework.

Sometimes you will want a broader range of transactions, including operations on the same database outside of Mego. To accomplish this, you must open the connection and start the transaction yourself, then tell the data context to use the open database connection and use the existing transaction on that connection.

To do this, you must define and use a constructor in your context class that inherits from a DbContext constructor with existing connection parameters and a contextOwnsConnection boolean.
```c#
using (var conn = new SqlConnection("...")) 
{ 
    conn.Open(); 
    using (var context = new BloggingContext(conn, contextOwnsConnection: false)) 
    { 
    } 
}
```
## Distributed Transactions
If you need to coordinate on a larger scale, you can use environmental affairs.
> The following code is taken from EntityFramework official website
```c#
using (var scope = new TransactionScope(
    TransactionScopeOption.Required, 
    new TransactionOptions { IsolationLevel = IsolationLevel.ReadCommitted }))
{
    var connection = new SqlConnection(connectionString);
    connection.Open();
    try
    {
        var command = connection.CreateCommand();
        command.CommandText = "DELETE FROM dbo.Blogs";
        command.ExecuteNonQuery();

        var options = new DbContextOptionsBuilder<BloggingContext>()
            .UseSqlServer(connection)
            .Options;

        using (var context = new BloggingContext(options))
        {
            context.Blogs.Add(new Blog { Url = "http://blogs.msdn.com/dotnet" });
            context.SaveChanges();
        }

        scope.Complete();
    }
    catch (System.Exception)
    {
        
    }
}
```

[\[Document Index\]](EN_Index)