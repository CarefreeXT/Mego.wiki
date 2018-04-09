# Modeling Advanced Topics
There are many other situations in the modeling process. Here are the useful features of this framework for solving such problems.
## Function Mapping
We can map the specified CLR function to a system function or a custom function in the database. This feature is used to supplement database function interactions that are not provided in the framework.
```c#
public class OrderManageEntities : DbContext
{
    public OrderManageEntities(string name)
        : base(name)
    { }

    [DbFunction("GetSno")]
    public int GetSno()
    {
        throw new NotImplementedException();
    }
}
```
Normally we will use these functions in LINQ expressions, which the framework will apply to the submitted SQL statement.
## Inheritance
We also support data object inheritance in the same way as EF. In the inherited data object, a piece of data will be vertically split into multiple tables for storage. During the use process, the framework will make this assembly process transparent. For example, the following code creates a set of data objects with inheritance:
```c#
public class MyContext : DbContext
{
    public DbSet<Blog> Blogs { get; set; }
    public DbSet<RssBlog> RssBlogs { get; set; }
}

public class Blog
{
    public int BlogId { get; set; }
    public string Url { get; set; }
}
[Table(nameof(RssBlog), true)]
public class RssBlog : Blog
{
    public string RssUrl { get; set; }
}
```
## Relationship
Relationship refers to the complex object or collection property in the object. The relationship between this framework and EF is different. EF emphasizes the pairing of relationships, which is determined by the thinking of the database relationship. However, Mego is much closer to the object logic, we only care about the object associated with an object or collection property in the current object, and the primary foreign key relationship between the two objects, so there is no one-to-one and all so in Mego. For the concept of one-to-many, many-to-many relationships, we use three data annotations to describe all the relationships.
### 1. Situation One
Usually the relationship between the two data objects is the primary key of the B object recorded in the A object, then you can create an object attribute to the B object in the A object.
```c#
public class OrderDetail
{
    public int Id { get; set; }

    public int OrderId { get; set; }

    [ForeignKey("OrderId", "Id")]
    public virtual Order Order { get; set; }
}
```
### 2. Situation Two
Usually the relationship between the two data objects is the primary key of the A object recorded in the B object, then you can create a collection attribute to the B object in the A object.
```c#
public class Order
{
    public int Id { get; set; }
    
    [InverseProperty("OrderId", "Id")]
    public virtual ICollection<OrderDetail> Details { get; set; }
}
```
### 3. Situation Three
This situation is to deal with more complicated situations, it is different from the above two cases, A objects and B objects are logically related, but there is no association at the data level, their relationship is stored in the third C In the object, for example the following code example:
```c#
public class Order
{
    public int Id { get; set; }
    
    [Relationship(typeof(OrderDetail), "OrderId", "Id", "ProductId", "Id")]
    public virtual ICollection<Product> Products { get; set; }
}
```

[\[Document Index\]](EN_Index)