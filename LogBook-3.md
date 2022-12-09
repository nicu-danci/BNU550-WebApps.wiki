# CO550 LogBook 3 (20%)


## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 6.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-6.0)     

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

## [**Link to GitHub repository**](https://github.com/nicu-danci/RazorPagesMovie)


<br>
 <b>Home page</b> <br>
<img src="https://github.com/nicu-danci/BNU550-WebApps/blob/main/rzpMovies.jpg" width="900"/> <br> <br>

<br>
 <b>Movie list</b> <br>
<img src="https://github.com/nicu-danci/BNU550-WebApps/blob/main/rzpMovies2.jpg" width="900"/> <br> <br>




 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 6.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-6.0&tabs=visual-studio)     

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate
## [**Link to GitHub repository**](https://github.com/nicu-danci/MvcMovie)


<br>
 <b>Home page</b> <br>
<img src="https://github.com/nicu-danci/BNU550-WebApps/blob/main/MCVmovies.jpg" width="900"/> <br> <br>

<br>
 <b>Movie list</b> <br>
<img src="https://github.com/nicu-danci/BNU550-WebApps/blob/main/MCVmovies2.jpg" width="900"/> <br> <br>

## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

[ASP.NET Core 6.0 Razor Pages Contoso Tutorial ](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/intro?view=aspnetcore-6.0&tabs=visual-studio)

Provide suitable evidence in the form of screenshots that you have:<br>
5. Successfully setup the ASP.NET core web app<br>
6. Configured a model<br>
7. Scaffolded the model <br>
8. Initialised a database and seeded the database<br>

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

## [**Link to GitHub repository**](https://github.com/nicu-danci/RazorPagesContosoUniversity)


<br>
 <b>Home page</b> <br>
<img src="https://github.com/nicu-danci/BNU550-WebApps/blob/main/rzpContoso.jpg" width="900"/> <br> <br>

<br>
 <b>Students list</b> <br>
<img src="https://github.com/nicu-danci/BNU550-WebApps/blob/main/rzpContoso2.jpg" width="900"/> <br> <br>

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

[ASP.NET Core 6.0 MVC Contoso Tutorial](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/intro?view=aspnetcore-6.0)

Provide suitable evidence in the form of screenshots that you have:<br>
5. Successfully setup the ASP.NET core web app<br>
6. Configured a model<br>
7. Scaffolded the model <br>
8. Initialised a database and seeded the database <br>

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate
## [**Link to GitHub repository**](https://github.com/nicu-danci/MVC_Contoso)


<br>
 <b>Home page</b> <br>
<img src="https://github.com/nicu-danci/BNU550-WebApps/blob/main/mvcContoso.jpg" width="900"/> <br> <br>

<br>
 <b>Students list</b> <br>
<img src="https://github.com/nicu-danci/BNU550-WebApps/blob/main/mvpContoso2.jpg" width="900"/> <br> <br>

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

Entity Framework helps to reduce development time and development cost. It provides auto-generated code and allows developers to visually design models and mapping of databases. It allows easy mapping of Business Objects. It helps to perform fast CRUD operations in .NET Applications, which direct database querying does not have. ParTech Media (2020)

[INSERT ANSWER HERE]

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First
- Code First

• Database First

Database first allows you to use Entity Framework (EF). EF designer provides an interface by generating a data model from the classes and properties which correspond to existing database objects such as tables and columns.

• Model First

Creating a model first in an edmx. File using EF. This file stores model and mapping information. This works if you don’t have a database yet. The EF designer generates statements to create the database.

• Code First

Code your own classes and properties first that correspond to tables and columns. You can use your code to create the database using code first migrations to automate the process producing the database. Migrations also allow you to update the synchronisation of your database schema changes when your data model changes. You can choose code first for new development unless you want to use a graphical designer to model database objects and relationships.

EF designer only works with Database First and Model First. Project dependent, it may be better suited to avoid Entity Framework designer (code first). This could be if you need more control of your project/ database. (ajcvickers, 2020)

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

[INSERT ANSWER HERE]

## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

In ASP.NET Razor pages we are writing our code first and implementing EF to create the database from our code. 

[INSERT ANSWER HERE]


***

References

ajcvickers (2020). Creating a Model - EF6. [online] docs.microsoft.com. Available at: https://docs.microsoft.com/en-us/ef/ef6/modeling/ [Accessed 20 Oct. 2021].

ParTech Media (2020). Introduction to Entity Framework. [online] [www.partech.nl](http://www.partech.nl/). Available at: https://www.partech.nl/nl/publicaties/2020/11/introduction-to-entity-framework# [Accessed 20 Oct. 2021].