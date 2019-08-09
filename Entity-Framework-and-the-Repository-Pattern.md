For relational mapping, the Gremmer project will be using Microsoft's ORM Entity Framework.

The repository pattern allows us to switch to another type of database without many changes. The repository, however, should not have the semantics of a database. It’s not updating or saving, it is simply a collection of objects in memory. These changes are made to the database via a Unit of Work. A Unit of Work is referred to as a single transaction that involves multiple operations of insert/update/delete. Similar to the ViewModel in the MVVM pattern, the repository is a middleman between the entity controller and the database context.

Related Material:
* [Repository Pattern with C# and Entity Framework, Done Right](https://www.youtube.com/watch?v=rtXpYpZdOzM) (26 Minute Video)
* [Unit of Work in Repository Pattern](https://www.c-sharpcorner.com/UploadFile/b1df45/unit-of-work-in-repository-pattern/) (Read)