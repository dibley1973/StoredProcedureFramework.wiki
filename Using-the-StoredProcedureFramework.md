# Using the StoredProcedureFramework

## Representing Stored Procedures in Code

### General Rules
To represent a Stored Procedure in the StoredProcedureFramework we need to create a **P**lain **O**ld **C**LR **O**bject class for. The stored procedure class must inherit from the **StoredProcedureBase** base class which exists in the **Dibware.StoredProcedureFramework** namespace of the framework. The **StoredProcedureBase** base class demands two type parameters; **TReturn** and **TParameters**. 

The **TReturn** type parameter define the type that represents a single row in the result set. 
The **TParameters** type parameter defines the type that represents the collection of parameters which the stored procedure requires.

The class will also require one of three constructor signatures:
The first constructor option `ctor(TParameters parameters)` just takes an argument of the type that is defined by the **TParameters ** type parameter. This is the bare minimum needed to construct a stored procedure and can be used if the stored procedure has the same name as the class which represents it and if the stored procedure is owned by the **dbo** schema and custom attributes are not being used to set the schema and procedure names.

The second constructor option takes a the procedure name as string as well as
`ctor(string procedureName, TParameters parameters)`

`ctor(string schemaName, string procedureName, TParameters parameters)`


### The most basic type of stored procedure
The most basic type of stored procedure has no parameters and returns no result.