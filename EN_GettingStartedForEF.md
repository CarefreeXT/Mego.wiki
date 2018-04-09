# Migrating from EF6/EFCore to Mego Framework
If you have EntityFragmework6 or EntityFragmeworkCore development experience, you will find that the two frameworks are very similar when you first encounter the Mego framework. This article will help you understand the differences between the two and the way to migrate from EF6/EFCore to Mego.

Mego itself was developed based on the ideas of EF6 and EFCore. Therefore, many of the two approaches are interlinked. At the same time, in order to take into account ease of use, we have almost maintained the EF6 as the outermost API, but after all, they are Or two frameworks, but the surface similarity actually has a fundamental difference. Here we list a few important differences:
* There is no EDM model in Mego, we are highly flexible in order to implement object-to-data mapping, so we omit the intermediate model of this layer. We can support any table object that any CLR type maps to the database.
* There is no object change tracking in Mego. In order to save on creating redundant objects and improve performance, we are not as convenient as EF, but we can quickly complete the data transfer between the object and the database.
* The data relations in Mego are only logically related to the concept of multiplicity (one-to-one, one-to-many, and many-to-many, etc.). We don't pay attention to this in code implementation, so that we can create what we want with maximum flexibility. relationship.
* No additional database-specific assembly is needed in Mego. Like EF and many other ORM frameworks will implement an additional assembly for each database. At this point, Mego is different from all other frameworks. We will uniformly implement all supported databases to ensure that we have a consistent implementation for each type of database.

Below we will complete the process of migrating from EF to Mego.
## Code First Create EF
First of all, we first determine the database structure to operate, as shown below
![](GettingStartedForEF1.png)
Then we create a console project and add the ** Entity Data Model **, where we use the Code First pattern from the database, as shown in the following figure.
![](GettingStartedForEF2.png)
After a series of settings have been created to create a lot of code files, that is to complete the creation work, here we look at the generated data context object code.
```c#
using System;
using System.Data.Entity;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;

public partial class OrderModel : DbContext
{
    public OrderModel()
        : base("name=OrderModel")
    {
    }

    public virtual DbSet<Customer> Customers { get; set; }
    public virtual DbSet<OrderDetail> OrderDetails { get; set; }
    public virtual DbSet<Order> Orders { get; set; }
    public virtual DbSet<Product> Products { get; set; }
    public virtual DbSet<Warehouse> Warehouses { get; set; }

    protected override void OnModelCreating(DbModelBuilder modelBuilder)
    {
    }
}
```
## Modify Namespaces and Comments
Before preparing to do this step, you need to add a Nuget package reference to Mego. We need to adjust the namespaces in all generated code files. Will the following namespace
```c#
using System.Data.Entity;
using System.ComponentModel.DataAnnotations.Schema;
```
Change
```c#
using Caredev.Mego;
using Caredev.Mego.DataAnnotations;
```
Data context constructor to make adjustments
```c#
public OrderModel()
    : base("name=OrderModel")
{
}
```
Change
```c#
public OrderModel()
    : base("OrderModel")
{
}
```
Then delete the OnModelCreating method in the OrderModel object. If you need a relation object, you can refer to the related information of the relation configuration document.
Confirm that the data object class name is consistent with the data table. If it is inconsistent, add the comment like the following code.
```c#
[Table("Customers")]
public partial class Customer
{
}
```
## Demonstration Query
Here we have completed all the switching work, and now we can use Mego operation data.
```c#
using (var context = new OrderModel())
{
    var list = context.Customers.ToArray();
}
```
## Code Generation Tool
To facilitate everyday development, we plan to develop multiple database code generation tools for the Mego framework that can support command line invocation and integration into Visual Studio.

[\[Document Index\]](EN_Index)