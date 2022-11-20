# CO550 LogBook 4 (20%)
## Question 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

Scaffolding is a technique used by many MVC frameworks like ASP.NET, to generate code for basic CRUD (create, read, update, and delete) operations against your database effectively. Further you can edit or customize this auto generated code according to your need.

Similarly in ASP.NET Core scaffolding is a technique used to generate code at design time to support a number of common application scenarios when working with Entity Framework Core. The code generation tool is available as a NuGet package.

Scaffolding consists of page templates, entity page templates, field page templates, and filter templates. These templates are called Scaffold templates and allow you to quickly build a functional data-driven Website.

[INSERT ANSWER HERE]

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-6.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [INSERT YOUR SCREENSHOT HERE]

## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

Overposting is when a post to a Secret form value occurs. This is unwanted as you don't want the web page to set the Secret property. This could be done by a hacker using a tool such as fiddler. Without the Bind attribute limiting the fields that the model binder uses when it creates an instance, the model binder would pick up on that/a Secret value and use it to create the instance which the hacker specified.

This would then update the field in your database to something unwanted. This unwanted data can be used to modify state on the server. For example, a malicious user can set an IsAdmin field to true, even though you didn't render a form field for it. The model binder will dutifully bind the value to the request.

We use the Bind attribute protects against over-posting in create scenarios. The Bind attribute limits the fields that the model binder uses when it creates an instance. You can prevent overposting in edit scenarios by reading the entity from the database first and then calling TryUpdateModel, passing in an explicit allowed properties list. (Lock, 2020)

An alternative way to prevent overposting that's preferred by many developers is to use view models rather than entity classes with model binding. Include only the properties you want to update in the view model. (Rick-Anderson, 2021)

## Task 4 (20 marks) – Sort, Filter, Paging and Group

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [INSERT SCREENSHOTS HERE]

## Task 5 (20 marks) – Tutorial Work

[Complete the steps outlined on the ASP.NET Razor Pages tutorial – Part 4:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/migrations?view=aspnetcore-6.0&tabs=visual-studio)

•	Migrations
•	Create a complex data model

Provide evidence of the following in the form of screenshots:

Migrations:
-	Database successfully dropped
-	Initial migration successfully created

[Complex Data Models Part 5:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/complex-data-model?view=aspnetcore-6.0&tabs=visual-studio)      
-	Demonstrate the addition of data annotations on the model
-	Show that times are no longer visible on the Student listings for “Enrollment date”
-	Show client-side validation working on the Create New Student page
-	Successfully create and apply a new database migration
-	Update existing entities and create all new entities specified in tutorial
-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach


[INSERT SCREENSHOTS FOR EACH POINT ABOVE]

References

Lock, A. (2020). Preventing mass assignment or over posting with Razor Pages in ASP.NET Core. [online] Andrew Lock | .NET Escapades. Available at: https://andrewlock.net/preventing-mass-assignment-or-over-posting-with-razor-pages-in-asp-net-core/ [Accessed 15 Oct. 2021].

Rick-Anderson (2021). Tutorial: Implement CRUD Functionality - ASP.NET MVC with EF Core. [online] docs.microsoft.com. Available at: https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0 [Accessed 15 Oct. 2021].

