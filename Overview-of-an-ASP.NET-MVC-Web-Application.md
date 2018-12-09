This is an outline of what an ASP.NET MVC web application entails, mixed in with some points about web applications in general.

There are a number of kinds of "logic" in a web application. They include:

1. Responding to HTTP requests from the web browser
2. Presentation data logic (i.e. Give table rows where the total is less than zero a light red background)
3. Data serialization into [HTML](https://www.w3.org/TR/html52/), [JSON](https://json.org/), [XML](https://www.w3.org/XML/) or another format
4. Authentication (your username and password is correct, so log the user in)
5. Authorization (a user, after successfully logging in, is allowed to create a blog post)
6. Data validation (the username field is "required")
7. Enforcing business logic (the `totalAmount` argument is less than zero, so throw an `ArgumentOutOfRangeException`)
8. Data access logic and data mapping (getting stuff to and from a database)

These different kinds of logic end up as different "software layers," which in an object oriented language like C# is just fancy talk for groups of classes that do similar things. As an example, you might have one class that knows how to query a database for blog posts, and another class that knows how to map the resulting rows from the database to an instance of the `BlogPost` class in C#. These are two different classes, but they work together to perform **data access**, and as such are in the same "layer" of the application. Building on the notion of "layers," or groups of classes that are used for similar purposes, is [software design patterns](https://en.wikipedia.org/wiki/Software_design_pattern).

## Software Design Patterns

People wrote software &mdash; lots of software, in lots of different languages, over lots of years. They looked back on what they did and discovered they did certain things in a similar way across different applications and languages. They organized code in similar ways when encountering a certain problem. Named things a certain way. In short: they discovered **patterns** to how they organized and wrote code, and named the things in their code. We will explore a number of these patterns while building Chatter, starting with the Model-View-Controller pattern.

### The Model-View-Controller Software Design Pattern

The Model-View-Controller pattern, often abbreviated "MVC", is a user interface design pattern that attempts to answer these questions:

1. Where does the data come from?
2. How is data displayed to the user?
3. What handles events and actions from the user?
4. And last, and probably most importantly: How to keep those three things separate?

Numbers 1 through 3 above loosely translate to the M, the V and the C in the MVC design pattern:

1. Where does the data come from? Models!
2. How is data display to the user? Views!
3. What handles events and actions from the user? Controllers!

The MVC design pattern did not originate with the Web. This pattern originated in natively compiled and installed applications, like Microsoft Word or Google Chrome (think: download an installer, and double-click on it). Controllers handled events like the user clicking a button, or typing text into a text field. Since the thing the user interacts with in a web application is in the web browser, web applications do not respond to user events. They respond to HTTP requests. An HTTP request is a stand-in for user events in an MVC web application, so these are handled by *Controllers*.

What exactly constitutes a controller, model or view depends on the application framework being used. An application framework is basically a bunch of classes that are already written which take care of the monotonous, generic stuff you have to do on every web page, so you as the code author can focus on solving your customer's specific problem. The application framework we will use to build Chatter is [ASP.NET MVC](https://www.asp.net/mvc). This is Microsoft's implementation of the Model-View-Controller pattern for web applications modeled after the [Ruby on Rails](https://rubyonrails.org/) framework for the [Ruby language](https://www.ruby-lang.org/en/). Why did Microsoft do this? Because Ruby on Rails was popular. People were talking about it a lot, and it gave Microsoft a proven foundation to build a new framework.

