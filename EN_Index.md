# Mego Development Documentation

[\[中文文档\]](CN_Index)

[Welcome to Mego](EN_Home)

[Quick Overview](EN_Introduce)
* Get Mego
* Model
* Query
* Save Data
## Getting Started
[Quick Start](EN_GettingStarted)
* Create Project
* Installing Nuget Package
* Create a connection string
* Creating Models and Data Contexts (Adding References)
* Initialize the database
* Demo Add and Query Operations

[Migrating from EF6/EFCore to Mego Framework](EN_GettingStartedForEF)
* Code First Create EF
* Modify Namespaces and Comments
* Demonstration Query
* Code Generation Tool

## Create A Model
[Data Annotation Modeling](EN_CreateModelBase)
* Primary Key Conventions
* Identity Colummn
* Exclude Property
* Concurrency Control
* Nullable Property
* Length
* String
* Precision

[Database Modeling](EN_CreateModelForDB)
* Table Mapping
* Column Mapping
* Data Type
* Computed Column

[Modeling Advanced Topics](EN_CreateModelAdvanced)
* Function Mapping
* Inheritance
* Relationship

## Query Data
[Basic Query](EN_QueryBase)
* Load All Data
* Loading Single Data
* Summary Query
* Query Filter
* Query Projection
* Query Pagination
* Inner Join Query
* Left Join Query
* Multiple Query Connections

[Complex Query](EN_QueryComplex)
 * Group Summary Query
 * Group Query and Paging
 * Group Query and Summary
 * Join Group Query and Paging

[Loading Relational Data](EN_QueryLoadRelation)
* Loading Object Properties
* Loading Collection Properties
* Loading Data and Filtering
* Multilevel Loading and Filtering
* Loading Relational Data and Paging
* Loading Relational Data and Aggregation

## Data Commit
[Basic Save Operation](EN_CommitBase)
* Adding Data
* Update Data
* Delete Data
* Multiple Submissions At Once

[Save Relational Data](EN_CommitRelation)
* Add Relationship
* Change Relationship
* Delete Relationship

[Data Property Generated Value](EN_CommitValueGenerate)
* Purpose and Mode of Value Generation
* Identity Column Generated Value
* Database Generated Values
* Generated Value In Memory
* Custom Generated Values

[Complex Save Operation](EN_CommitAdvanced)
* Specify Property To Add Data
* Specifying Property For Change Data
* Condition To Delete Data
* Jointly Add Data
* Jointly Updating Data
* Jointly Delete Data

[Handle Concurrency Conflicts](EN_CommitConcurrency)
* Concurrency Control Implementation
* Timestamp Description

[Transactions](EN_CommitTransaction)
* Default Behavior
* Local Transactions
* Distributed Transactions

## Advanced Theme
[Anonymous Object Manipulation](EN_AnonymousObject)
* Anonymous Object Query
* Adding Data Using Anonymous Objects
* Update Data Using Anonymous Object
* Delete data Using Anonymous Object

[Native SQL Operations](EN_RawSQLOperate)
* Value Query
* Data Query
* Execute the stored procedure
* Execute SQL Commands

[Database Provider](EN_DatabaseProvider)
* SQL Server
* MySQL
* SQLite
* SQL Server Compact
* PostgreSQL
* Oracle
* Firebird
* Access
* Excel
* Sybase
* DB2
* SAP HAHA