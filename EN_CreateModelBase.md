# Data Annotation Modeling
The Mego framework uses a set of conventions to build models based on CLR classes. You can specify additional configurations to supplement or overwrite content discovered through conventions.

**All data objects in Mego must have a primary key**. The difference between EF and EF is that the framework only supports the syntax of data annotations to build the model. After the framework is automatically discovered, the model definition can be changed only through other interfaces. We use a simple and straightforward way to declare, for example:
```c#
public class Blog
{
    [Key]
    public int BlogId { get; set; }

    public string Url { get; set; }
}
```
Commonly used data annotation feature classes are
```c#
using Caredev.Mego.DataAnnotations;
```
Under the namespace.
## Primary Key Conventions
We agree that a primary key attribute named Id or \<type *name*\>Id will be configured as the current data object.
```c#
class Car
{
    public string Id { get; set; }

    public string Make { get; set; }
    public string Model { get; set; }
}
```
```c#
class Car
{
    public string CarId { get; set; }

    public string Make { get; set; }
    public string Model { get; set; }
}
```
You can use data annotations to force one or more property to be the primary key. The following is an example of a single primary key and a composite primary key:
```
class Car
{
    [Key]
    public string LicensePlate { get; set; }

    public string Make { get; set; }
    public string Model { get; set; }
}
```
```c#
public class Warehouse
{
    [Key, Column(nameof(Id), Order = 1)]
    public int Id { get; set; }
    [Key, Column(nameof(Number), Order = 2)]
    public int Number { get; set; }

    public string Name { get; set; }
    public string Address { get; set; }
}
```
If you declare the data object as a composite primary key.
## Identity Colummn
There are many databases that support identity columns (self-incrementing). Using this feature, you can declare that an attribute is controlled by the database self-increment, and you can specify the start and step of the increment.
```c#
public class Blog
{

    [Identity(1, 1)]
    public int BlogId { get; set; }

    public string Url { get; set; }
}
```
## Exclude Property
You can specify that a property in the data object does not participate in the mapping, and if the property is read-only, the framework automatically excludes it, which has the same effect as the mandatory declaration exclusion feature.
```c#
public class Blog
{
    public int BlogId { get; set; }
    public string Url { get; set; }

    [NotMapped]
    public DateTime LoadedFromDatabase { get; set; }
}
```
## Concurrency Control
Like EF, this framework supports optimistic concurrency, where you can declare one or more attributes to participate in concurrent checks when submitting.
```c#
public class Person
{
    public int PersonId { get; set; }

    [ConcurrencyCheck]
    public string LastName { get; set; }

    public string FirstName { get; set; }
}
```
## Nullable Property
Indicates whether the current property can be empty.
```c#
public class Blog
{
    public int BlogId { get; set; }

    [Nullable(false)]
    public string Url { get; set; }
}
```
## Length
The configuration length provides hints to the data store about the appropriate data type for a given attribute. The maximum length applies only to arrays or variable-length data types, such as byte[].
```c#
public class Blog
{
    public int BlogId { get; set; }

    [Length(500, false)]
    public byte[] Image { get; set; }
}
```
## String
The string type in the CLR will be mapped to a variety of string storage types in the database. This feature determines the corresponding actual type. For example, the following code declares that the Url property is nvarchar(500) in the SQL Server database.
```c#
public class Blog
{
    public int BlogId { get; set; }

    [String(500, false)]
    public string Url { get; set; }
}
```
## Precision
The data type column used to configure the precision information, such as decimal.
```c#
public class Product
{
    public int Id { get; set; }

    [Precision(12,4)]
    public decimal Price { get; set; }
}
```

[\[Document Index\]](EN_Index)