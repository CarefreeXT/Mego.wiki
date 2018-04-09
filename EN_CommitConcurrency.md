# Handle Concurrency Conflicts
Concurrency refers to the situation where multiple processes or users access or change the same data in the database at the same time. Concurrency control refers to a specific mechanism used to ensure data consistency when there are concurrent changes.

Mego implements optimistic concurrency control, which means it allows multiple processes or users to make changes independently without the overhead of synchronization or locking. In an ideal situation, these changes do not interfere with each other and can therefore be successful. In the worst case, two or more processes will try to make conflicting changes, and only one of them should succeed.
## Concurrency Control Implementation
Property configured as concurrent tokens are used to implement optimistic concurrency control: whenever an update or delete operation is performed, the system automatically compares the values ​​in the database with the submitted values. Since we do not track objects like EF, we cannot compare them. The original value of the object.

If the values ​​match, the operation can be completed.
If the values ​​do not match, Mego assumes that other users have performed the conflict and abort the current transaction.
The case where another user performs an operation that conflicts with the current operation is called a concurrency violation.

On a relational database, Mego contains WHERE checks for concurrent token values ​​in clauses of any UPDATE or DELETE statement. After the statement is executed, Mego will read the number of affected rows.

If the number of affected rows does not match the expectation, a concurrency violation is detected and Mego will raise a DbCommitConcurrencyException.

For example, we may need to configure Person to be a concurrent token on LastName. Any updates to Person will then include a concurrency check in the WHERE clause:
```sql
UPDATE [Person] SET [FirstName] = @p1
WHERE [PersonId] = @p0 AND [LastName] = @p2;
```
## Timestamp Description
Because the timestamps of different databases are not the same, the timestamps in Mego have the following two feature combinations.
1. Database value generation feature
2. Concurrent token features
For example, the following example, in MySQL, the timestamp is the date and time, Mego can not modify the UpdateDate this property, but this property will participate in the submission of concurrency checks, when the data changes will return a new value from the database.
```c#
public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; }
    [ConcurrencyCheck]
    [GeneratedValue(EGeneratedPurpose.InsertUpdate)]
    public DateTime UpdateDate { get; set; }
}
```

[\[Document Index\]](EN_Index)