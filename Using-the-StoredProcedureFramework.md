# Using the StoredProcedureFramework

## Representing Stored procedures in code

### General Rules
To represent a Stored Procedure in the StoredProcedureFramework we need to create a plain old CLR object class. The class must inherit from the "StoredProcedureBase" base class which exists in the "Dibware.StoredProcedureFramework" namespace of the framework. The "StoredProcedureBase" base class demands two type parameters; TReturn and TParameters. The TReturn type parameter define the type that represents a single row in the result set. The TParameters type parameter defines the type that represents the collection of parameters which the stored procedure requires.



### The most basic type of stored procedure
The most basic type of stored procedure has no parameters and returns no result.