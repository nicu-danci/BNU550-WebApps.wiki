# CO550 LogBook 4 (20%)
## Question 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful<br><br>
Many MVC frameworks, including [ASP.NET](http://asp.net/), employ the scaffolding approach to efficiently produce code for fundamental CRUD (create, read, update, and delete) activities against your database. The automatically produced code can be further edited or customised as needed. 

Similar to how scaffolding is used in [ASP.NET](http://asp.net/) Core, this method generates code at design time to support a variety of application scenarios when using Entity Framework Core. 

Page templates, entity page templates, field page templates, and filter templates make up scaffolding. These templates, which are also known as scaffold templates, let you create a useful data-driven website rapidly.

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-6.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view


## [**Link to GitHub repository RazorPages**](https://github.com/nicu-danci/RazorPagesContosoUniversity)


<br>
 <b>Student details</b> <br>
<img src="https://github.com/nicu-danci/BNU550-WebApps/blob/main/rzpContoso3.jpg" width="900"/> <br> <br>



## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.<br><br>

Overposting happens when a hacking event includes a post to a secret form value. Without the Bind feature restricting the fields that the model binder uses when it produces an instance, attackers can use tools like fiddler to establish a secret property. The model binder would then pick up on the secret value and utilise it to construct the instance that the attacker indicated. The database field would then be updated with unauthorized information, which may be exploited to change the server's status. An IsAdmin field, for instance, can be changed to true by a malicious attacker even though a form field for it wasn't shown. The value will be bound to the request by the model binder.
In creation scenarios, the Bind property is utilised to prevent overposting.  When generating an instance, the model binder is restricted in what fields it may utilise by the Bind property. In edit cases, overposting may be avoided by reading the object from the database first, then executing TryUpdateModel while supplying an explicit list of acceptable properties. 
to avoid overpositng, many developers prefer to utilise view models instead of entity classes with model binding which contain just the attributes needed to update in the schematic. 

## Task 4 (20 marks) – Sort, Filter, Paging and Group

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

## [**Link to GitHub repository RazorPages**](https://github.com/nicu-danci/RazorPagesContosoUniversity)


<br>
 <b>Search by name</b> <br>
<img src="https://github.com/nicu-danci/BNU550-WebApps/blob/main/search.jpg" width="900"/> <br> <br>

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

