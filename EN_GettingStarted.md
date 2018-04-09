# Quick Start
We will create a simple data addition and query to demonstrate the use of Mego. The demo uses Visual Studio 2017 as a development tool and SQL Server 2012 as a database.
## Create Project
First we create a project named MegoGetStarted console, as shown in the following figure.
![](GetStarted1.png)
## Installing Nuget Package
Finding Caredev.Mego from Nuget's package manager in Visual Studio can install Mego as shown below.
![](GetStarted2.png)
## Create a connection string
This step requires the connection string to connect to the database.
```xml
<connectionStrings>
  <add name="MegoGetStarted"
       connectionString="data source=.;initial catalog=MegoGetStarted;integrated security=True;MultipleActiveResultSets=True;"
       providerName="System.Data.SqlClient" />
</connectionStrings>
```
Addition, the providerName property in the connection string We are completely in accordance with the ADO.NET habit, without making any changes.
## Creating Models and Data Contexts (Adding References)
Before we officially begin coding, we need to make sure to add a reference to the Mego namespace in the code file.
```c#
using Caredev.Mego;
```
Then we can create the model and data context.
```c#
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
}
public class MegoDemoContext : DbContext
{
    public MegoDemoContext()
        : base("MegoGetStarted")
    { }
    public DbSet<Student> Students { get; set; }
}
```
## Initialize the database
Mego can't automatically create databases like EF, so you need to manually create an empty database named MegoGetStarted. However, Mego can help create tables, relations, and other objects in the database. Here we use the following code to initialize the data table.
```c#
using (var db = new MegoDemoContext())
{
    var operate = db.Database.Manager.CreateTable<Student>();
    db.Executor.Execute(operate);
}
```
It should be noted that this code can only be executed once. The second time it will repeatedly create a table and report an error.
## Demo Add and Query Operations
After doing the above work, we can officially start using Mego to operate on the database.
```c#
using (var db = new MegoDemoContext())
{
    var item = new Student()
    {
        Id = 1,
        Name = "Student"
    };
    var operate = db.Students.Add(item);
    db.Executor.Execute(operate);

    var list = db.Students.ToArray();
}
```
Above we inserted a piece of data and found out all the data.

Doing a complete entry DEMO.

[\[Document Index\]](EN_Index)