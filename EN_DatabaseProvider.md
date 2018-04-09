# Database Provider
Mego as a powerful ORM framework also provides support for multiple databases. We use a completely different approach from other ORMs to support multiple databases. Our philosophy is
>ORM For Any ADO.NET Data Source

Any data source that supports ADO.NET can use Mego to complete the ORM function. As long as the following two conditions are met, you can quickly access Mego.
1. The data source supports ADO.NET access.
2. The data source supports or partially supports SQL statement-based SQL92 access.

For developers of Mego, you can truly seamlessly switch between different versions of the database, and you don't need to change any code. Mego guarantees a high degree of consistency among different database implementations. However, this is not absolute, for example if you want to switch from SQL Server to Oracle, but you have used the identity column feature, which is not available in Oracle. In order to solve this problem, we propose the concept of database advanced features. It is as if each graphics card has its own concept of Capability in DirectX development. Mego is also based on the idea that the system needs to have the ability of the current database to perform certain operations. To be successful.

Below we take the .NET Framework development as an example to illustrate the switch from SQL Server to PostgresSQL database. Only need to modify the connection string and provider name in the configuration file.
```xml
<add name="OrderManage"
     connectionString="data source=.;initial catalog=OrderManagementDatabase;integrated security=True;MultipleActiveResultSets=True;"
     providerName="System.Data.SqlClient" />
```
Switching
```xml
<add name="OrderManage"
     connectionString="Database=OrderManagementDatabase;Username=postgres;Password=qwer.1234;Host=localhost"
     providerName="Npgsql" />
```
Here's the name of the program we're used to conforming to ADO.NET's customary general provider namespace. However, it can be manually specified in the code.

The following lists the databases and versions that Mego already supports and will support in the future.
## SQL Server
Supports SQL Server 2005 and later versions.
## MySQL
Support MySQL5.6 and later (MySQL5.5 test).
## SQLite
Supports SQLite 3.
## SQL Server Compact
Supports SQL Server Compact 4.0 (not open).
## PostgreSQL
PostgresSQL 9.3 is currently under development.
## Oracle
## Firebird
## Access
## Excel
## Sybase
## SAP HAHA
## Informix
## DB2

What is not stated above is the database that the plan needs to develop and support.

About DB2, Informix, SAP HAHA These three databases have been unable to obtain a trial version or a development version because of official or export regulations. We hope that friends with resources or have more database support can email me (carefreext@hotmail.com).

[\[Document Index\]](EN_Index)