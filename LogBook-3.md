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
<img src="https://github.com/nicu-danci/BNU550-WebApps/blob/main/mvcContoso2.jpg" width="900"/> <br> <br>

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

Entity Framework aids in cutting down on both development time and cost. It offers auto-generated code and enables database mapping and model construction for developers, as well as making business object mapping simpler. Direct database querying lacks the ability to execute quick CRUD activities, which is a benefit of.NET application.



## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First
- Code First

The database first concept allows the use of Entity Framework (EF). By creating a data model from the classes and characteristics that correspond to actual database objects like tables and columns, EF Designer creates an interface.

Creating a model first in an edmx. File using EF enables the file to store the model and mapping information. This works if there's no database created by having the EF designer generate statements to create the database.

By initially defining classes and attributes that correspond to the tables and columns, code-first migrations automate the process of building the database. Migrations allow the synchronisation of database schema changes as the data model changes. The best approach for new developments is to code first. EF designer only works with Database First and Model First and depending on the project, it may be better suited to avoid Entity Framework designer (code first). 


## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

In ASP.NET Razor pages we are writing our code first and implementing EF to create the database from our code. 




