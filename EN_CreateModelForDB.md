# Database Modeling
We also provide some other features for customizing the database's corresponding data structure.
## Table Mapping
By default, the framework uses the CLR type name as the table name of the actual database. When the two are inconsistent, this feature can be used to force the table name.

[Table("blogs")]
public class Blog
{
    public int BlogId { get; set; }
    public string Url { get; set; }
}
```
## Column Mapping
By default, the framework uses the CLR attribute name as the column name of the actual database. You can use this feature to force column names when they are inconsistent.
```c#
public class Blog
{
    [Column("blog_id")]
    public int BlogId { get; set; }

    public string Url { get; set; }
}
```
## Data Type
The data type refers to the database-specific type of column to which the attribute is mapped.
```c#
public class Blog
{
    public int BlogId { get; set; }
   
    [Column(nameof(Url), "varchar(200)")]
    public string Url { get; set; }

    [Column(nameof(Rating), "decimal(5, 2)")]
    public decimal Rating { get; set; }
}
```
## Computed Column
Computed columns are columns whose values ​​are calculated in the database. Computed columns can use the other columns in the table to calculate their values. Some databases also support computed column persistence. They can also be declared. The properties of the computed column are not sent to the database when submitted.
```c#
public class Person
{
    public int PersonId { get; set; }

    public string FirstName { get; set; }

    public string LastName { get; set; }

    [Computed("[LastName] + ', ' + [FirstName]")]
    public string DisplayName { get; set; }
}
```

[\[Document Index\]](EN_Index)