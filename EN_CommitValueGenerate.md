# Data Property Generated Value
This feature is used to generate the desired value for the specified property when the data is inserted or updated. Mego provides a very flexible implementation to satisfy the automatic assignment of various data submissions.
## Purpose and Mode of Value Generation
The purpose of generating values ​​in Mego must be to insert data or update data, and we have no relation to the separate management of these two purposes.
There are four kinds of value generation modes that can be applied to attributes:
1. Identity column
2. Database generation
3. Expression generation
4. Generated in memory
## Identity Column Generated Value
For example, the data object Id attribute of the following example object, Customer, is treated as an identity column when it is added, and the corresponding value is returned from the database after the object is successfully inserted.
```c#
public class Customer
{
    [Identity(1,1)]
    public int Id { get; set; }

    public string Name { get; set; }
}
```
## Database Generated Values
As shown in the following example, the data object of the object Customer will return the submitted value from the database after the insert or update succeeds, and this will cause the value in memory to be ignored when the data is submitted.
```c#
public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; }
    [GeneratedValue(EGeneratedPurpose.InsertUpdate)]
    public Database CreateDate { get; set; }
}
```
## Generated Value In Memory
This model is still in development.
## Custom Generated Values
This is a very flexible way to generate values. In this mode, you need to define a LINQ expression yourself to submit data when the data is submitted using the execution result of the database expression translated by the expression. Will return the corresponding result. For example, we first define a value generation feature for obtaining the current time.
```c#
public class GeneratedDateTimeAttribute : GeneratedExpressionAttribute
{
    public GeneratedDateTimeAttribute(EGeneratedPurpose purpose = EGeneratedPurpose.Update)
        : base(purpose)
    {
        Expression = Expression.MakeMemberAccess(null, typeof(DateTime).GetProperty(nameof(DateTime.Now)));
    }
}
```
We then apply this feature to the specified attribute, for example:
```c#
public class Customer
{
    public int Id { get; set; }

    [GeneratedDateTime(EGeneratedPurpose.InsertUpdate)]
    public Database UpdateDate { get; set; }
}
```
When the data object Customer inserts or updates, it will perform the current database time to update the UpdateDate field.

[\[Document Index\]](EN_Index)