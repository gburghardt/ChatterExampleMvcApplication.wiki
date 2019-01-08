**Previously &laquo; [Overview of an ASP.NET MVC Web Application](https://github.com/gburghardt/ChatterExampleMvcApplication/wiki/Overview-of-an-ASP.NET-MVC-Web-Application)**

---

Let's get started building Chatter, after all you're not here to just read.

1. Clone the Chatter git repository: https://github.com/gburghardt/ChatterExampleMvcApplication.git
2. Open SQL Server Management Studio and connect to your localhost database
3. Open the following file: `ChatterExampleMvcApplication/SqlServerDataAccess/Sql/InitDb.sql`
4. Run this file in SQL Server Management Studio

The InitDb.sql file will create the database tables needed for Chatter.

Now go to the ChatterExampleMvcApplication folder in File Explorer, and open the Chatter.sln file. This is the visual studio solution file.

First, a quick tour of the solution:

* Domain &mdash; This is a class library that has the business logic classes for Chatter. These classes enforce logic that is agnostic of the user interface.

* SqlServerDataAccess &mdash; This is another class library whose main responsibility is interacting with a SQL Server database to store and retrieve all the chatter people will post.

* Web &mdash; This is the ASP.NET MVC web application which will provide the user interface people interact with.

