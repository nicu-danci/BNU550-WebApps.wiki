# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
1. What is it?<br><br>
Git is a free distributed version control system (VCS), making it an effective tool for sharing, collaborating, and conveniently tracking changes on any set of files. These features facilitate a permanent work record and grant access to previous code versions. Additionally, it encourages and simplifies team collaboration for programmers working on the same project by permitting simultaneous and combined edits into a single source. <br><br>
2. What is commit, push and pull<br><br>
Committing and pushing are Git commands used for publishing local workstation repository content to a remote repository. The committed work can be reviewed before it is pushed to the remote and can function as a checkpoint or reminder (e.g. “Added a README with information about our project”) for future project changes necessary prior to network sharing. Once the commits are ready for publishing, the push command will upload all changes onto the remote repository where other programmers and Git users can review them.  
When working with branches, the pull request enables peer feedback on future code changes. Once a pull request is initiated, the programmers can collaborate, debate and analyse proposed changes published to a branch in a repository on GitHub. Follow-up commits can then be submitted before work changes are merged into the base branch.<br><br>

3. What is clone<br><br>
Git clone is a Git command line utility used to target and generate a copy of the specific repository. The git repository created onto a cloud can employ the clone command to make a local copy, then sync the two using Git. This facilitates bug fixes, file additions or deletions, and the pushing of larger commits. The editing tool may also be used as opposed to the GitHub UI. Cloning a repository also pulls down all the Git repository data, including all versions of every file and folder for the project. This is advantageous for project experimentation since it allows constant access to earlier versions.<br><br>
4. What is branching<br><br>
Branching is a regular element of the development process in Git. Essentially, git branches are a link to a snapshot of repository changes. Regardless of size, any problem fix will create a new branch to include the changes. Branches may be used to separate work that isn't quite suitable for inclusion in the finished product, allowing experimentation with new concepts or new feature creation in a contained area of the repository. The Git flow branching strategy includes master and develops as the two main branches and feature, release, and hotfix as supporting branches with various intended uses.<br><br>
5. What is a pull request<br><br>
Code review and merging are combined into a single collaborative process using pull requests. Once a feature or bug has been introduced or fixed, the developer starts the process of merging the changes into the upstream branch by creating a pull request. The code is then presented for examination and approval by additional team members before it is accepted. Pull requests allow collaboration review for prospective adjustments on any ongoing commits.<br><br>
6. What is an Issue<br><br>
GitHub Issues is a pre-installed issue-tracking system that is available in all GitHub repositories. It’s commonly used as the project develops to report errors and ask for features. An issue can be linked to existing work in a pull request and will reflect the cross-reference for traceability and once the pull request merges, the linked issue automatically closes. Issues are a great way to track improvements or bugs and to keep track of all the open tasks due for further development. They also can be a useful tool when communicating on other open-source projects about ideas or defects. Bigger projects benefit from a project board that can store diverse issues and help to organize and prioritize the development. <br><br>


## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minification is the process of reducing the amount of code and markup in script files and web pages. It's one of the primary techniques used to lower website load times and bandwidth use. Significantly increasing site accessibility and performance through minification results in a better user experience. Users who want to reduce their bandwidth use while browsing the web and who visit websites through limited data plans will also find it useful. (Imperva, 2019).



## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is a free and open-source CSS framework for creating contemporary websites and online apps that are responsive and mobile-first. It features HTML, CSS and JavaScript based design templates for typography, forms, buttons, navigation, and other UI interface components. Bootstrap is used by software engineers for a variety of reasons. It is simple to use, open-source, contains a lot of components, a good grid system with up to 12 columns to generate content alignment, style for numerous HTML elements ranging from typography to buttons, and JavaScript plugin compatibility, making it even more flexible. Bootstrap is excellent for building responsive CSS that adapts to different devices. Among other things, it can be used to assure uniformity and prevent cross-browser difficulties.  (M.O., Jacob Thornton, and Bootstrap, 2020).




## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

Users may utilise "Identity" with ASP.NET, which is an API that allows login capabilities in ASP.NET Core MVC web applications. Login information will be saved in identity, but this may be set to utilise the SQL database as well. ASP.NET Core has several tools and frameworks to help safeguard applications, such as built-in identity providers, which makes for a far more secure and time-efficient sign-up and login than a personal designing. 



## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

The ‘int?’ is a nullable integer representing the undefined value of an underlying value type.



## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers.<br><br>
MVC, which stands for Model View Controller, is a design pattern used in the development of applications, notably web applications. The model divides an application into three major groups of components: Models, Views, and Controllers. MVC is more of an architectural pattern than a full-fledged application.
The model is the heart of the MVC design pattern and it’s the backend that contains all the data logic. It is the application's dynamic data structure, independent of the user interface. It directly maintains the application's data, logic, and rules. A model type is totally designed by the programmer in Smalltalk-80. In WebObjects, Rails, and Django, a model type often represents a table in the application's database.
The term view refers to any visual representation of data, such as a table, chart, or diagram and it’s the frontend or graphical user interface (GUI). It is feasible to have several perspectives on the same data, such as a bar chart for management and a tabular view for accountants. A view in Smalltalk-80 is only a picture of a model; it doesn't take user input. A view in WebObjects represents an entire user interface component, such as a button or menu, and does accept user input. However, views in WebObjects and Smalltalk-80 are designed to be versatile and assemblable. Because HTML templates play the role of the view in Rails and Django, a view in their scheme specifies an in-browser user interface rather than directly representing a user interface widget. Django calls this type of object a "template" in light of this. This approach places relatively less emphasis on small, composable views; a typical Rails view has a one-to-one relationship with a controller action.
The controller is the application's brain that regulates how data is presented. The controller receives input and translates it into model or view commands. It is described as the application's brains that regulate how data is presented. Controllers are responsible for controlling the way that a user interacts with an MVC application. The controller contains the flow control logic for an ASP.NET MVC application and determines what response to send back to a user when a user makes a browser request. A controller is just a class (e.g. C#) and its actions e.g. Index() is exposed by a controller class e.g. HomeController() and returns a view. A Smalltalk-80 controller is responsible for handling user input events such as button pushes and mouse movement. At any one moment, each controller has one associated view and model, despite the fact that one model object may hear from several controllers. At any one moment, only one controller, the "active" controller, gets user input; the currently active controller is set by a global window manager object. If user input causes a change in a model, the controller will signal the model to change, but the model must then notify its views to update. The controller acts as a go-between for the views and the models in WebObjects while the views manage user input. There might only be one controller for each application or window. The controller contains a large portion of the application-specific functionality. Instead of calling this object a controller, Django refers to it as a "view". An operation that receives a web request and delivers a web response is known as a Django view. To build the answer, it could employ templates.<br><br>
 
2. Razor syntax, Using C# mixed with html in your Views/Pages?<br><br>
Pages can also be thought of as views. An HTML template with incorporated Razor markup is called a view. In order to create a webpage that is transmitted to the client, Razor markup interacts with HTML markup in code. Views in ASP.NET Core MVC are.cshtml files that can use Razor markup and the C# programming language. Typically, view files are organised into folders with names that correspond to each controller in the programme. The C# code is stored "behind" the page in ASP.NET Core Razor Pages.<br><br>
3. The MVVM design pattern used by Razor Pages<br><br>
Model-View-ViewModel (MVVM) is a structural design pattern that splits items into three different categories. Models hold application data and are often simple classes or structures. Visual components and controls are shown on the screen through views and are typically UIView subclasses. View models convert data from models into values that may be shown on a view. They can be used as references as they are frequent classes. The MVVM structure closely resembles the Model-View-Controller (MVC). View controllers certainly exist in MVVM, but they play a much smaller role than they do in the MVC architecture. With OnGet and OnPost methods, the MVVM paradigm in Razor Pages strongly couples the web functionality with the code-behind, which serves as the ViewModel.<br><br>

4. Explain Dependancy Injection<br><br>
Dependency injection (DI) is the procedure of providing a resource that a specific section of code demands in the context of object-oriented programming (OOP) software architecture. Dependency refers to the necessary resource, which is frequently an element of the programme itself. As a form of control inversion, DI tries to divide the problems of creating objects from those of utilising them, resulting in loosely linked applications. The pattern makes sure that an object or function that wants to utilise a certain service won't need to understand how to create it. Instead, the external code (an "injector") supplies the receiving "client" (object or function) with its requirements.


